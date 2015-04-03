# What is Mara? #
Mara is a design and implementation for developing Hadoop MapReduce jobs in Java. Mara grew out of the need to simplify and standardize the process.

## Design Goals ##
The primary design goal is simple: eliminate as much of the boilerplate configuration method calls as possible, and replace them with a combination of explicit annotations and logical defaults. We should do as much by convention or through reflection as possible to keep things uncluttered and clear. Secondary goals include lessening or eliminating the need to explicitly subclass framework components, and removal of the main method in drivers through the use of a standard container. It would be useful to `cache mechanism, if possible leveraging it to pass objects into MapReduce components.

## Replacing the Boilerplate ##
The majority of the annotations are replacements for the various job configuration methods used by nearly all MapReduce jobs to specify the various components, inputs, outputs, etc. The canonical “WordCount” job includes several method calls on the job to configure the inputs, outputs, and various framework components. We also call static methods on the FileInputFormat and FileOutputFormat classes for configuring out input and output paths (See  Figure 1).

These calls may be replaced using the annotations below:
| Annotation | target | comments |
| ---------- | ------ | -------- |
| @Driver    | 	TYPE  |	Specifies a driver. Value is driver’s id used by container |
| @JobInfo   |	FIELD |	The Job to configure. Includes job name. |
| @MapperInfo |	FIELD |	The Job’s mapper |
| @CombinerInfo | FIELD	| The Job’s combiner |
| @ReducerInfo | FIELD | The Job’s reducer |
| @FileInput | FIELD | Used for setting input path and format. Default input path is ${context.input} |
| @FileOutput | FIELD | Used for setting output path and format. Default output path is ${context.output} |
| @KeyValue | FIELD | Specifies key/value pairs for inputs and outputs. |

- [Mara WordCount](https://github.com/conversant/mara/wiki/Introduction:-WordCount-using-Mara-Annotations)