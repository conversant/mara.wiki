The `mara-examples` project includes several runnable jobs highlighting the key features of the framework. These are all deployable out-of-the-box against a Hadoop MR2 installation.

driver id              | description
---------------------- | -----------
`annotated-wordcount-v1` | The classic MapReduce WordCount implemented with mara annotations
 `annotated-wordcount-listener` | Demonstrates adding a listener to a Mara job
 `named-outputs-example` | Demonstration of the `@NamedOutput` annotation
 `wordcount-blacklist` | Classic word count with a 'blacklist' of words as a distributed resource using `@Distribute` and `@Resource` annotations.
 `avro-input-output-example` | Shows how to run jobs with Avro format inputs/outputs
 `avro-multiple-output-example` | Multiple outputs using Avro

These may be run using the default [RunJob](The-RunJob-Container) command-line container:

``` bash
hadoop jar mapreduce-examples-job.jar com.conversantmedia.mapreduce.tool.RunJob driver-id [options]
```
