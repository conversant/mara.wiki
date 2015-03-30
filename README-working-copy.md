# Mara - Annotations for MapReduce

Mara is a set of Java annotations and MR2-compatible implementation for rapid development of 
production-quality batch jobs using MapReduce.

## Contents
 - [Key Features](#key-features)
 - [Installation](#installation)
    - [Maven dependency](#maven-dependency)
 - [Quickstart](#quickstart)
 - [Examples](#examples)
 - [Annotations](#annotations)
   - [Job and Driver Configuration](#job-and-driver-configuration)
     - [@Driver](#driver)
     - [@DriverContext](#driver-context)
     - [@Option](#option)
 	 - [@JobInfo](#jobinfo)
 	 - [@MapperInfo](#mapperinfo)
 	 - [@ReducerInfo](#reducerinfo)
 	 - [@CombinerInfo](#combinerinfo)
 	 - [@Sorter](#sorter)
 	 - [@Grouping](#grouping)
 	 - [@Partitioner](#partitioner)
   -[Input/Output](#input-output)
 	 - [@FileInput](#fileinput)
 	 - [@FileOutput](#fileoutput)
 	 - [@MultiInput](#multiinput)
 	   - [@Input](#input)
 	 - [@NamedOutput](#namedoutput)
 	 - HBase
 	    - [@TableInput](#tableinput)
 	    - [@TableOutput](#tableoutput)
 	    - [@MultiTableInput](#multitableinput)
 	 - Avro
 	    - [@AvroNamedOutput](#avronamedoutput)	 
 	- [Resource Distribution over Distributed Cache](#resource-distribution-over-distributed-cache)
 	 - [@Distribute](#distribute)
 	 - [@Resource](#resource)
 	- [Driver Lifecycle](#driver-lifecycle)
 	 - [@Validate](#validate)
 	 - [@DriverInit](#driver-init)
 	 - [@JobIniti](#job-init)
 	 - [@DriverCleanup](#drivercleanup)
 - [Unit Testing](#unit-testing)

## Key Features
###### > *Simplified configuration of Jobs*
Mara's primary goal was to remove much of the boilerplate involved in configuring a MapReduce job, while
retaining the core concepts and framework components. It eliminates the long chains of `job.setX...` typical of standard Hadoop/Java MapReduce and 
replaces them with a combination of explicit Java annotations, reflection, and convention over configuration.

###### > *Automatic detection and configuration of key-value types*.
Another annoyance of configuring MapReduce is the need to explicitly tell Hadoop about your key/value 
inputs and outputs...and keep these in-sync with the type parameters applied to the component classes and unit tests. In the majority of cases, mara will detect
and configure these for you automatically - including map-only jobs. If you change your types in your component class, 

Although the framework provides annotations for specifying key-value pairs input/output from each stage of a job (via the `@KeyValue` annotation), in the majority of cases manual
configuration isn't necessary. The container will use the generic type parameters applied to your component classes to configure the key-value pairs appropriately.

###### > *Easily share resources among components*
The distributed cache is a very useful mechanism for MapReduce. However it's also rather tedious to use and requires appropriate resource management. Mara introduces the `@Distribute` and `@Resource` tags for 
'sending' a serializable object or primitive to the mapreduce component where it's needed without developer concern for the mechanics. This useful *abstraction* also makes it easy to write unit tests, replacing the
distribution mechanism to one appropriate for a test environment. 

###### > *Easily test annotated jobs using MRUnit*. 
The `mara-test` package includes base test cases that leverage your annotated driver. This makes it possible to test your driver along with your job while making it far eesier to keep your unit
test cases 'in-sync' with changes to the job. Furthermore, as mentioned, the `@Distribute` and `@Resource` abstractions are supported so you can exercise resource distribution without requiring 
the test be run on a Hadoop client with a functioning distributed cache. 

###### > *Command-line container for driver execution*
The default `com.conversantmedia.mapreduce.tool.RunJob` container that ships with Conversant Mara bootstraps annotated driver classes and provides information on the available 
drivers including id, version, description, and implementation class.

###### > *Command-line argument configuration and type conversion*
Mara provides the `@Option` tag to configure command-line options, validate required arguments, and provide a default help message specific to your driver. Automatic type conversion eliminates the need to
manually convert string values into the types required by the job.

###### > *Support for HBase, Avro, and multiple inputs/outputs*
In addition to the above, Mara already includes support for Avro inputs and output, multiple inputs and outputs, and HBase tables. And adding new tags is as easy as implementing a simple handler interface. 

## Installation
### Maven dependency 

```xml
<dependency>
	<groupId>com.conversantmedia</groupId>
	<artifactId>mara-core</artifactId>
	<type>jar</type>
	<version>0.9</version>
</dependency>
```

## Quickstart
*to be written*

## Examples
The `mara-examples` project includes several example jobs that are deployable out-of-the-box against a Hadoop 2 distribution.

driver id              | description
---------------------- | -----------
`annotated-wordcount-v1` | The classic MapReduce WordCount implemented with mara annotations
 `annotated-wordcount-listener` | Demonstrates adding a listener to a Mara job
 `named-outputs-example` | Demonstration of the `@NamedOutput` annotation
 `wordcount-blacklist` | Classic word count with a 'blacklist' of words as a distributed resource using `@Distribute` and `@Resource` annotations.
 `avro-input-output-example` | Shows how to run jobs with Avro format inputs/outputs
 `avro-multiple-output-example` | Multiple outputs using Avro

These may be run using the default `RunJob` command-line container:

``` bash
hadoop jar mapreduce-examples-job.jar com.conversantmedia.mapreduce.tool.RunJob driver-id [options]
```

## Annotations

### Job and Driver Configuration
#### `@Driver`
Applied at the *class level* to the driver class, this annotation is used by the container to identify available drivers and output helpful information if description, version, etc. are set.
Additionally you can use this annotation to apply one or more listeners to the driver. If you don't specify an id, the container should generate one for you based on the class name. The convention
is to convert all letters to lower case and split on embedded capitals, inserting a hyphen between at the word splits. It will also trim the words 'Driver' or 'Tool' from the end of the class name.

##### Example Usage:
```java
@Driver("annotated-wordcount-v1")
public class AnnotatedWordCount { ... }
```

##### Elements:
| element | type | default value | description | required? |
| ------- | :--: | :-----: | ----------- | :-------: |
| value | string | *derived from driver class name* | id (unique to job jar) used by container to identify and execute this driver | N |
| version | string | *null* | software version | N |
| description | string | *none* | user-friendly description | N |
| listener | Class or array of classes implementing `ToolListener` | *null* | For handling driver lifecycle events | N | 
| context | Class | *null* | Sets the context for the job. Not typically used. | N |

#### `@DriverContext`
Field-level annotation marking which Java class (simple POJO) to use as our context.
The context specifies and models command-line argument values.

##### Example Usage:
```java
//Specify the context to use throughout the job
@DriverContext
private DriverContextBase context;
```

#### `@Option`
A field-level annotation for configuring a command-line option.

##### Elements:
| element | type | default value | description | required? |
| ------- | :--: | :-----: | ----------- | :-------: |
| name | string | annotated property | the long argument name | N |
| shortName | "cmdParam"	specifies the -f short flag name in the command line	no	""
description="A description of what this parameter does"	specifies the help info on the command line parameter	no	""
argName	
no	""
argCount=2	specifies the number of arguments expected after flag	no	1
required=true	specifies whether or not the parameter is required	no	false
defaultValue="defaultVal"	specifies a default value for the parameter if none is entered	no	""
Usage example:
```java
public class WordcountContext extends DriverContextBase {
	@Option(required=true, argName="local-file", description="Blacklist to apply to the wordcount.")
	private String blacklist; //the name or the variable to access via context.blacklist
}
```

#### `@JobInfo`
The @JobInfo annotation is applied at the field level to the `Job` instance in your driver. 

##### Example Usage:
```java
@JobInfo(value="Annotated Word Count v1")
@MapperInfo(WordCountMapper.class)
@ReducerInfo(WordCountReducer.class)
@FileInput(TextInputFormat.class)
@FileOutput(TextOutputFormat.class)
private Job job;
```

##### Elements:
| element | type | default value | description | required? |
| ------- | :--: | :-----: | ----------- | :-------: |
| name/value | string | *null* | A human-readable name of the job | N |
| numReducers | int |	*null* | Set the number of reducers used	| N |
| map | `@MapperInfo` | *null* | Sets the mapper via the `@MapperInfo` annotation | No |
| reduce | `@ReducerInfo` | *null* | Sets the reducer via the `@ReducerInfo` annotation |	No |
| combine | `@CombinerInfo` | *null* | Sets the combiner via the `@CombinerInfo` annotation | No |
| sorter | `@Sorter` | *null* |	Sets the sorter via the `@Sorter` annotation | No |
| grouping | `@Grouping` | *null* | Sets the grouping class via the `@Grouping` annotation | No |
| partitioner | `@Partitioner` | *null* | Sets the partitioner via the `@Partitioner` annotation |No |

#### `@MapperInfo`
Parameters	Description	Required	Default
value=Mapper.class	specifies the mapper class to be used by the job	yes	org.apache.hadoop.mapreduce.Mapper.class
output=@KeyValue(key=LongWritable.class, value=Text.class)	specifies the output types of the mapper	no	@KeyValue defaults (currently key=void.class value=void.class)

#### `@ReducerInfo`
Parameters	Description	Required	Default
value=Reducer.class	specifies the reducer class to be used by the job	no	org.apache.hadoop.mapreduce.Reducer.class
output=@KeyValue(key=LongWritable.class, value=Text.class)	specifies the output types of the reducer	no	@KeyValue defaults (currently key=void.class value=void.class)

#### `@CombinerInfo`
Parameters	Description	Required	Default
value=Combiner.class	sets a combiner class	no	org.apache.hadoop.mapreduce.Reducer.class

#### `@FileInput`
Parameters	Description	Required	Default
value=TextInputFormat.class	set the class to be used for handling file input	no	FileInputFormat.class
path="${context.input}"	set where to get the filepath from	no	"${context.input}"

#### `@FileOutput`
Parameters	Description	Required	Default
value=TextOutputFormat.class	set the class to be used for handling file output	no	FileOutputFormat.class
path="${context.output}"	set where to get the output path from	no	"#{context.output}"

#### `@MultiInput`
Parameters	Description	Required	Default
value={@Input(mapper=Mapper1.class,format=AvroKeyInputFormat.class),
@Input(mapper=Mapper2.class,path="${context.input2}"}
Use @Input annotations to specify which input format and mapper to use on a per-path basis	yes	none

#### `@Input`
Only to be used within the @MultiInput annotation
Parameters	Description	Required	Default
mapper=mapper.class	sets the mapper class to be used by that input	no	Mapper.class
path="${context.input}"	sets where to get the input path from	no	"${context.input}"
format=AvroKeyInputFomat.class	sets the class to be used for handling file input	no	TextInputFormat.class

#### `@Sorter`
Parameters	Description	Required	Default
value=Sorter.class	sets a sorter class	no	NULLCOMPARATOR.class

#### `@Grouping`
Parameters	Description	Required	Default
value=Grouping.class	sets a grouping class	no	NULLCOMPARATOR.class

#### `@Partitioner`
Parameters	Description	Required	Default
value=Partitioner.class	sets a partitioner class	no	NULLPARTITIONER.class


#### `@Distribute`
Used to distribute values from the Tool class to the mapper and reducer classes. It can used over a variable or method (note the method is called once on setup or tool). This annotation must be coupled with a corresponding @Resource annotation in the mapper/reducer.
```java
//distributes command line parameter to mappers
@Distribute
@Option(required=true, argName="local-file", description="Blacklist to apply to the wordcount.")
private String blacklist;
 
//distributes a value from a method to the mappers
@Distribute
public Set<String> getBlacklist() throws IOException {
	Set<String> blacklist = null;
	if (StringUtils.isNotBlank(context.blacklist)) {
		blacklist = new HashSet<String>();
		InputStreamReader reader = null;
		try {
			FileSystem fs = FileSystem.get(new Configuration());
			FileStatus file = fs.getFileStatus(new Path(context.blacklist));
			reader = new InputStreamReader(fs.open(file.getPath()));
			for (String line : IOUtils.readLines(reader)) {
				blacklist.add(line);
			}
		}
		finally {
			IOUtils.closeQuietly(reader);
		}
	}
	return blacklist;
}
```

### Mapper/Reducer Annotations

#### `@Resource`
Parameters	Description	Required	Default

#### `@NamedOutput`
Parameters	Description	Required	Default
value="mpprofile"	Sets the name when you dont' need any other options. Supports OGNL expressions in braces prefixed by a '$'	No	"default"
name="${context.property}"	Sets the name. Synonymous with value - designed primarily for use when you're setting multiple options and don't want to use 'value=""'.	No	"default"
type=@KeyValue(key=LongWritable.class, value=Text.class)	Key/value type to output.	No	@KeyValue defaults (currently key=void.class value=void.class)
format=TableOutputFormat.class	Output format class	No	TextOutputFormat.class
countersEnabled=true	Sets MultipleOutputs.setCountersEnabled(Boolean)	No	false
Avro Annotations
@AvroJobInfo()
Parameters	Description	Required	Default
inputKeySchema	Avro class containing the SCHEMA$ for AvroKey schema	no	com.dotomi.mapreduce.common.tool.annotation.AvroDefault.class
inputValueSchema	Avro class containing the SCHEMA$ for AvroValue schema	no	com.dotomi.mapreduce.common.tool.annotation.AvroDefault.class
mapOutputKeySchema	Avro class containing the SCHEMA$ for AvroKey schema	no	com.dotomi.mapreduce.common.tool.annotation.AvroDefault.class
mapOutputValueSchema	Avro class containing the SCHEMA$ for AvroValue schema	no	com.dotomi.mapreduce.common.tool.annotation.AvroDefault.class
outputKeySchema	Avro class containing the SCHEMA$ for AvroKey schema	no	com.dotomi.mapreduce.common.tool.annotation.AvroDefault.class
outputValueSchema	Avro class containing the SCHEMA$ for AvroValue schema	no	com.dotomi.mapreduce.common.tool.annotation.AvroDefault.class
@AvroNamedOutput()
Parameters	Description	Required	Default
value (same as name)	output name	no	"default"
name (same as value)	output name	no	"default"
record	Avro class containing the SCHEMA$ for the output	yes	
format	OutputFormat to use	no	org.apache.avro.mapreduce.AvroKeyOutputFormat
countersEnabled	should counters be enabled	no	false
Miscellaneous Annotations
@DriverCleanup()
Marker for the method to be called after the MapReduce job completes.
@DriverContext()
Tags a bean as the context for the job.
@DriverInit()
Tags the method to call to initialize the tool. This method is called before the job is configured.
@JobInit()
Tags the method to call to initialize the job. This method is called after the job is created/configured but before it is submitted. In the below example a MultipleTableInput scan is implemented since there is currently no annotation to support it (as of 8/28/2014).
@JobInit
public Job jobInit() throws IOException {
	Configuration conf = job.getConfiguration();
	HBaseConfiguration.merge(conf, HBaseConfiguration.create(conf));
 
	List<Scan> scans = getScans();
 
	TableMapReduceUtil.initTableMapperJob(scans, TableMapper.class, Text.class,
				Text.class, job);
	return job;
}
@KeyValue()
This annotation is typically only used inside other annotations when specifying output/input types.
Parameters	Description	Required	Default
key=LongWritable.class	sets the output key type	Yes	void.class
value=Text.class	sets the output value type	Yes	void.class
@ToolInit()
Tags the method to call to initialize the tool. This method is called before.

## Unit Testing
