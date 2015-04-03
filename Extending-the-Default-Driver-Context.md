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