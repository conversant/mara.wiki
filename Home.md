# Mara Annotations for MapReduce – A Design for Faster, Cleaner MapReduce Development #

## Contents ##

- What is Mara?
 - [Design Goals](#design-goals)
 - [Replacing the Boilerplate](#replacing-the-boilerplate)
 - [Example: Word Count](#example-word-count)
 - [Unit Testing](#unit-testing)
 - [Additional Features](#additional-features)
- [Quickstart](Quickstart%3A-WordCount-using-Mara-Annotations)
- Annotations
 - [Driver Lifecycle Annotations](Driver-Lifecycle-Annotations)
 - [Extending the Default Driver Context](Extending-the-Default-Driver-Context)
 - [Distributed Resources and Dependency Injection](Distributed-Resources-and-Dependency-Injection)
- [The RunJob Container](The-RunJob-Container)
- [Unit Testing](Unit-Testing)
- [Examples](Mara-Examples)
- [Roadmap](Roadmap)


## What is Mara? ##
Mara is a _design_ and _implementation_ for developing Hadoop MapReduce jobs in Java. Mara grew out of the need to simplify and standardize the process in use at Conversant.

## Design Goals ##
The primary design goal is simple: eliminate as much of the boilerplate configuration method calls as possible, and replace them with a combination of explicit annotations and logical defaults. We should do as much by convention or through reflection as possible to keep things uncluttered and clear. Secondary goals include lessening or eliminating the need to explicitly subclass framework components, and removal of the main method in drivers through the use of a standard container. It would be useful to `cache mechanism, if possible leveraging it to pass objects into MapReduce components.

## Replacing the Boilerplate ##
The majority of the annotations are replacements for the various job configuration methods used by nearly all MapReduce jobs to specify the various components, inputs, outputs, etc. The canonical “WordCount” job includes several method calls on the job to configure the inputs, outputs, and various framework components. We also call static methods on the FileInputFormat and FileOutputFormat classes for configuring out input and output paths 

These calls may be replaced using the sample of available [job configuration](job-configuration-annotations)
below:

| Annotation | target | comments |
| ---------- |:------:| -------- |
| @Driver    | 	TYPE  |	Specifies a driver. Value is driver’s id used by container |
| @JobInfo   |	FIELD |	The Job to configure. Includes job name. |
| @MapperInfo |	FIELD |	The Job’s mapper |
| @CombinerInfo | FIELD	| The Job’s combiner |
| @ReducerInfo | FIELD | The Job’s reducer |
| @FileInput | FIELD | Used for setting input path and format. Default input path is ${context.input} |
| @FileOutput | FIELD | Used for setting output path and format. Default output path is ${context.output} |

**More on annotations...**
 - [Driver Lifecycle Annotations](driver-lifecycle-annotations)
 - [Job Configuration](job-configuration-annotations)
 - [Distributed Dependency Injection](distributed-resources-and-dependency-injection)
 - [Multiple Inputs and Outputs](multiple-inputs-and-outputs)
 - [HBase-related Annotations](hbase-related-annotations)
 - [Avro-related Annotations](avro-related-annotations)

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

[More examples...](https://github.com/conversant/mara/wiki/Mara-Examples)

## Unit Testing ##
Mara supports unit testing and TDD for MapReduce through the Apache [MRUnit](http://mrunit.apache.org/) project. Although MRUnit makes unit testing MapReduce feasible, there are still numerous headaches with writing and maintaining these tests. First, the driver class isn’t exercised in standard MRUnit. This often means [_copying_ code](http://en.wikipedia.org/wiki/Don%27t_repeat_yourself) and manually porting to the MRUnit equivalent. It also leaves no coverage for your base configuration which can result in problems that are only exposed upon deployment to a full Hadoop environment. 

Because you must essentially translate the driver configuration into MRUnit, future changes to your driver configuration must also be duplicated in the unit tests. This can become rather tedious and error prone. Furthermore effective testing of certain jobs – such as those employing Avro or MultipleOutputs – require the use of mocks to work properly. 

Also, for testing with `MultipleOutputs` typically need to create a method in mappers or reducers for directly injecting the mock version. Not a huge problem, but it’s always awkward to add code to a production class solely for the purpose of unit testing.

Mara eliminates these complexities and removes the need to separately write bootstrap code for annotated drivers in the majority of cases.

[More on unit testing...](https://github.com/conversant/mara/wiki/Unit-Testing)

## Additional Features ##

 - Reflection to detect output key/value types on mappers and reducers.
 - Runtime parameter value support using OGNL expressions 
 - @NamedOutput annotation on Mapper/Reducer classes for bootstrapping MultipleOutputs. 
 - MultipleInputs and MultipleTableInput support
 - `@TableInput` annotation for basic HBase table scans. Presently supports creating default Scan or providing bean property for runtime creation of custom Scan bean.
 - `@TableOutput` configures for outputting to HBase.
