# What is Mara? #
Mara is a _design_ and _implementation_ for developing Hadoop MapReduce jobs in Java. Mara grew out of the need to simplify and standardize the process in use at Conversant.

## Design Goals ##
The primary design goal is simple: eliminate as much of the boilerplate configuration method calls as possible, and replace them with a combination of explicit annotations and logical defaults. We should do as much by convention or through reflection as possible to keep things uncluttered and clear. Secondary goals include lessening or eliminating the need to explicitly subclass framework components, and removal of the main method in drivers through the use of a standard container. It would be useful to `cache mechanism, if possible leveraging it to pass objects into MapReduce components.

## Replacing the Boilerplate ##
The majority of the annotations are replacements for the various job configuration methods used by nearly all MapReduce jobs to specify the various components, inputs, outputs, etc. The canonical “WordCount” job includes several method calls on the job to configure the inputs, outputs, and various framework components. We also call static methods on the FileInputFormat and FileOutputFormat classes for configuring out input and output paths 

These calls may be replaced using the annotations below:

| Annotation | target | comments |
| ---------- |:------:| -------- |
| @Driver    | 	TYPE  |	Specifies a driver. Value is driver’s id used by container |
| @JobInfo   |	FIELD |	The Job to configure. Includes job name. |
| @MapperInfo |	FIELD |	The Job’s mapper |
| @CombinerInfo | FIELD	| The Job’s combiner |
| @ReducerInfo | FIELD | The Job’s reducer |
| @FileInput | FIELD | Used for setting input path and format. Default input path is ${context.input} |
| @FileOutput | FIELD | Used for setting output path and format. Default output path is ${context.output} |
| @KeyValue | FIELD | Specifies key/value pairs for inputs and outputs. |

## Example: WordCount ##
Let's dive right into an example. The canonical WordCount is demonstrated below in 'traditional' MapReduce and re-implemented with Mara.

Here's the standard implementation:
```java
public class WordCount {
	public static void main(String[] args) {
		try {
			Job job = new Job(new Configuration(), "WordCount");

			job.setInputFormatClass(FileInputFormat.class);
			job.setOutputFormatClass(FileOutputFormat.class);

			job.setMapperClass(WordCountMapper.class);
			job.setReducerClass(WordCountReducer.class);
			job.setCombinerClass(WordCountReducer.class);

			job.setOutputKeyClass(Text.class);
			job.setOutputValueClass(IntWritable.class);

			FileInputFormat.addInputPath(job, new Path(args[0]));
			FileOutputFormat.setOutputPath(job, new Path(args[1]));

			job.waitForCompletion(true);

                } catch (Exception e) {
			e.printStackTrace();
		}
	}
}
```

The rewritten driver is shown below. In addition to requiring fewer lines of code, we also gain the benefit of a fully ‘production ready’ job including support for Hadoop configuration properties and overrides, friendly ‘help’ text, required argument checking, and useful debugging features such as the ability to dump the configuration options or perform a 'dry run.'

```java
@Driver("annotated-wordcount")
public class AnnotatedWordCount {

	@JobInfo(value="Annotated Word Count")
	@MapperInfo(WordCountMapper.class)
	@CombinerInfo(WordCountReducer.class)
	@ReducerInfo(WordCountReducer.class)
	private Job job;
}
```

## Lifecycle Annotations: @Validate, @DriverInit, @JobInit, and @DriverCleanup ##

As shown, `@Driver` is used to mark up your driver class and optionally provide a friendly name or id for the container, a description, and a version. Special lifecycle annotations may then be applied to methods in the driver class to be called by the container at the appropriate time.

| annotation | target | Comments |
| ---------- |:------:| -------- |
| @Validate | METHOD | Called following context creation and immediately before Job creation and initialization. The distinction between `@Validate` and `@DriverInit` is purely semantic. |
| @DriverInit | METHOD | Called just after @Validate method(s) |
| @JobInit | METHOD | Called immediately after job initialization |
| @DriverCleanup | METHOD | Called after the job is complete before the driver exits. |

## The @DriverContext ##
In the prior example, there was no explicit context bean. However, under the covers the framework created a default context used to establish, parse, and encapsulate the command line options. In many cases this default context, with `input`, `output`, and `archive` options, will be sufficient. 

When you require additional, or different, command line options you can provide your own *custom context*. To provide a context, create a bean (POJO) with the properties required and mark up the driver field containing this context with the `@DriverContext` annotation. Any properties on the context bean annotated with the `@Option` annotation will be initialized by the framework as a command line option. The container will populate these properties with the values provided on the command line.

### @Option properties (all optional): ###
| element | description | default |
|:-------:| ----------- | ------- |
| name | the 'long name' for this argument (i.e. `--theName`). | the bean property name |
| shortName | the single-character option (i.e. `-n`) | *null* |
| description | textual description used in help message | *null* |
| argName | friendly name for the argument used in help message | *null* |
| argCount | number of arguments to allow | 1 | 
| required | Specifies if this argument MUST be provided. If not, the *help* text will print and the driver terminates. | `false` |
| defaultValue | A default value for this property | the value of the bean property assigned at initialization |

If you’ve used Apache [commons-cli](http://commons.apache.org/proper/commons-cli/) these should look familiar as the framework leverages that library to configure and parse command line options. You may of course create a new context bean from scratch. If you merely wish to add options to the default, the class `com.conversantmedia.mapreduce.tool.DriverContextBase` may be extended instead, giving your driver code direct access to the default options.

### Example Extended Context ###
```java
public class MinimumWordCountContext extends DriverContextBase {
  @Option(description="Minimum times a word must appear before it is included.")
  private String minimum;
}
```

## Distributed Resources and Dependency Injection ##

There are two standard ways of passing information into your framework components. The simplest is through the Job Configuration instance. Though simple to use it is limited to primitive values and strings. Production-ready applications may want to employ constants and perhaps static methods for setting and retrieving these values. The Hadoop framework also provides a filesystem-based “distributed cache” that developers may leverage to deliver resources to tasktracker nodes at runtime. Though useful, it’s arguably less than intuitive and by default is limited to files. So if, for example, you need a complex object in your mappers that is dynamically specified at runtime, say marshaled from XML, you would likely place the XML file on the distributed cache and in each mapper instance pick it up from the local file system and unmarshal it. The framework presented here greatly simplifies the distribution of these types of resources, hiding the complexities of the distributed cache behind the annotations: `@Distribute` and `@Resource`.

### @Distribute ###

Driver or context properties you wish to make available in your Hadoop framework components may be annotated with the FIELD or METHOD level @Distribute annotation. If you annotate a method, the method will be invoked once during job initialization and its output distributed through the framework. Presently the annotation works with primitives, Strings, `org.apache.hadoop.fs.Path`, `java.io.File`, or any class that implements `java.io.Serializable`. Future enhancements will likely include support for serialization via [Kryo](https://github.com/EsotericSoftware/kryo).

### @Resource ###

To access the object in your Hadoop component – currently mappers and reducers are supported – annotate the class with either the Spring @Service stereotype annotation or the appropriate framework-specific `@MapperService`, `@CombinerService`, or `@ReducerService` annotations. Then annotate the member you wish to inject with the `@Resource` annotation. Basic type conversion will work as expected – for example Strings from the context will be converted to primitive values if they may be parsed into the target type. Legal casts will function as expected. Use the optional ‘name’ parameter if you wish the distributed name to differ from the target resource bean property.

### Using @Distribute and @Resource ###

In your driver:
```java
// Can apply at FIELD or METHOD level
@Distribute
public Set<String> getBlacklist() throws IOException {
	Set<String> blacklist = null;
	if (StringUtils.isNotBlank(context.blacklist)) {
		blacklist = new HashSet<String>();
		…<populate set>…
	}
	return blacklist;
}
```

In your mapreduce component:
```java
@Resource(name="blacklist")
private Set<String> blacklistedWords;
```

Unit Testing
I’m a big fan of “test driven development” and for MapReduce that means using the excellent MRUnit project. Although MRUnit makes unit testing MapReduce feasible, there are still numerous headaches with writing and maintaining tests. First, the driver class isn’t exercised in standard MRUnit. This leaves no coverage for your base configuration which can result in problems that are only exposed upon deployment to a full Hadoop environment. Additionally, because you must essentially translate the driver configuration into MRUnit, when revising code changes to the driver must be duplicated in the unit tests. This can become rather tedious at times. Furthermore effective testing of certain jobs – such as those employing Avro or MultipleOutputs – require the use of mocks to work properly. Although I’m a huge fan of mocks (especially with Mockito), there is much boilerplate that goes into the setup of your test cases. Also, for testing with MultipleOutputs we typically need to create a method in our Mappers or reducers for directly injecting the mock version. Not a huge problem, but it’s always awkward to add code to a production class solely for the purpose of unit testing. 
Annotated MapReduce eliminates these complexities and removes the need to separately write bootstrap code for annotated drivers in the majority of cases. 

The RunJob Container
Additional Features
•	Reflection to detect output key/value types on mappers and reducers.
•	Runtime parameter value support using OGNL expressions 
•	@NamedOutput annotation on Mapper/Reducer classes for bootstrapping MultipleOutputs. 
•	MultipleInputs configuration support
•	@TableInput annotation for basic HBase table scans. Presently supports creating default Scan or providing bean property for runtime creation of custom Scan bean.
•	@TableOutput configures for outputting to HBase.

The Implementation
I’d already developed an in-house Java MapReduce framework to standardize and simplify the creation of production-ready jobs. This framework consisted of a couple core classes to extend: a BaseTool class to act as a driver, and a ToolContext. The BaseTool is meant to act as the base class for the implementer’s driver. It provides basic scaffolding and extension points including a place to initialize the Hadoop Job. BaseTool is an abstract class implementing org.apache.hadoop.util.Tool, meant to be kicked off with the Hadoop ToolRunner. This provides built-in support for the GenericOptionParser to parse standard Hadoop CLI options before passing along to the subclass. A ToolContext class serves dual duty. It configures the command-line options and maintains and encapsulates state for the driver. The base context includes typical options for input and output paths as well as providing convenience options for dumping the configuration or performing a “dry run” that initializes the job without submitting it to the engine.

Future Directions


- [Mara WordCount](https://github.com/conversant/mara/wiki/Introduction:-WordCount-using-Mara-Annotations)