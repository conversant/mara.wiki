Mapreduce offers two standard ways of passing information into your framework components. The simplest is through the Job Configuration instance. Though simple to use it is limited to primitive values and strings. Production-ready applications may want to employ constants and perhaps static methods for setting and retrieving these values. The Hadoop framework also provides a filesystem-based “distributed cache” that developers may leverage to deliver resources to tasktracker nodes at runtime. 

Though useful, it’s arguably less than intuitive and by default is limited to files. So if, for example, you need a complex object in your mappers that is dynamically specified at runtime, say marshaled from XML, you would likely place the XML file on the distributed cache and in each mapper instance pick it up from the local file system and unmarshal it. The framework presented here greatly simplifies the distribution of these types of resources, hiding the complexities of the distributed cache behind the annotations: `@Distribute` and `@Resource`.

### @Distribute ###

Driver or context properties you wish to make available in your Hadoop framework components may be annotated with the FIELD or METHOD level @Distribute annotation. If you annotate a method, the method will be invoked once during job initialization and its output distributed through the framework. Presently the annotation works with primitives, Strings, `org.apache.hadoop.fs.Path`, `java.io.File`, or any class that implements `java.io.Serializable`. Future enhancements will likely include support for serialization via [Kryo](https://github.com/EsotericSoftware/kryo).

### @Resource ###

To access the object in your Hadoop component – currently mappers and reducers are supported – annotate the class with either the Spring @Service stereotype annotation or the appropriate framework-specific `@MapperService`, `@CombinerService`, or `@ReducerService` annotations. Then annotate the member you wish to inject with the `@Resource` annotation. Basic type conversion will work as expected – for example Strings from the context will be converted to primitive values if they may be parsed into the target type. Legal casts will function as expected. Use the optional ‘name’ parameter if you wish the distributed name to differ from the target resource bean property.

### Using @Distribute and @Resource ###

In your driver:
```java
// Simple FIELD-level annotation of a property
@Distribute
private String myProperty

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

// May also be applied to context-level elements
private static class MyContext extends DriverContextBase {
   @Distribute
   @Option(required=true, argName="string-value", description="A distributed cli option")
   private String myCliOption;
}
```

In your mapreduce component:
```java
@Resource(name="blacklist")
private Set<String> blacklistedWords;
```


## Unit Testing with Resource Distribution ##