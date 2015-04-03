I’m a big fan of test-driven development and for MapReduce that typically means using the excellent Apache [MRUnit](http://mrunit.apache.org/) project. Although MRUnit makes unit testing MapReduce feasible, there are still numerous headaches with writing and maintaining tests. First, the driver class isn’t exercised in standard MRUnit. This often means _copying_ code and manually porting to the MRUnit equivalent. It also leaves no coverage for your base configuration which can result in problems that are only exposed upon deployment to a full Hadoop environment. 

Because you must essentially translate the driver configuration into MRUnit, future changes to your driver configuration must also be duplicated in the unit tests. This can become rather tedious and error prone. Furthermore effective testing of certain jobs – such as those employing Avro or MultipleOutputs – require the use of mocks to work properly. 

Also, for testing with `MultipleOutputs` typically need to create a method in mappers or reducers for directly injecting the mock version. Not a huge problem, but it’s always awkward to add code to a production class solely for the purpose of unit testing.

Mara eliminates these complexities and removes the need to separately write bootstrap code for annotated drivers in the majority of cases.
