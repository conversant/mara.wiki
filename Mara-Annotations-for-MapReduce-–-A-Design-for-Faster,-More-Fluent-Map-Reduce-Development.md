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

- [Mara WordCount](https://github.com/conversant/mara/wiki/Introduction:-WordCount-using-Mara-Annotations)