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

## Basic Driver Setup
The basic driver class becomes very simple with minimal boilerplate.
```java
@Driver
public class MaraWordCount {
 
    @JobInfo("Mara Word Count v1")
    @MapperInfo(WordCountMapper.class)
    @ReducerInfo(WordCountReducer.class)
    private Job job;
}
```

I've omitted the mapper and reducer code, making this example artificially compact. However the lines above, when executed within Mara's [RunJob](The-RunJob-Container) container, constitute a complete production-ready job. By default the job expects the required arguments `--input` and `--output`.

## Executing `RunJob`

Driver Info Banner

Help message


