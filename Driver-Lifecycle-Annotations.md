## Lifecycle Annotations: @Validate, @DriverInit, @JobInit, and @DriverCleanup ##

As shown, `@Driver` is used to mark up your driver class and optionally provide a friendly name or id for the container, a description, and a version. Special lifecycle annotations may then be applied to methods in the driver class to be called by the container at the appropriate time.

| annotation | target | Comments |
| ---------- |:------:| -------- |
| @Validate | METHOD | Called following context creation and immediately before Job creation and initialization. The distinction between `@Validate` and `@DriverInit` is purely semantic. |
| @DriverInit | METHOD | Called just after @Validate method(s) |
| @JobInit | METHOD | Called immediately after job initialization |
| @DriverCleanup | METHOD | Called after the job is complete before the driver exits. |

