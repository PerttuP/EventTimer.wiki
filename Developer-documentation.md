# Developer documentation

This page describes the EventTimer architecture, implementation details and automated test cases. This document is directed to developers maintaining or developing the software further.

The project consists of multiple qt projects. The top level project [EventTimerHub](http://github.com/PerttuP/EventTimer/blob/master/EventTimerHub.pro) is a qt subdirs project containing all different parts of the project as its subprojects. Direct subprojects for the EventTimerHub project are [EventTimer](http://github.com/PerttuP/EventTimer/tree/master/EventTimer), [EventTimerExample](http://github.com/PerttuP/EventTimer/tree/master/EventTimerExample) and [UnitTests](http://github.com/PerttuP/EventTimer/tree/master/UnitTests).

## EventTimer
This section describes the contets of the EventTimer project, located in the [EventTimer](https://github.com/PerttuP/EventTimer/tree/master/EventTimer) directory.

### Directories and files.
The EventTimer project contains the actual implementation for the EventTimer component. EventTimer's source code files are divided into two directories: [inc](http://github.com/PerttuP/EventTimer/tree/master/EventTimer/inc) and [src](http://github.com/PerttuP/EventTimer/tree/master/EventTimer/src). The inc directory contains header files required to interact with the component. Component user needs to add this directory to his include path. The src directory contains all the implementation files (.cc) and header files for internal implementation. Component user never needs to refer to this directory, or even know anything about it.

In addition to source code files, the EventTimer directory contains [the qt project file](http://github.com/PerttuP/EventTimer/blob/master/EventTimer/EventTimer.pro) for the EventTimer subproject, [Doxyfile](http://github.com/PerttuP/EventTimer/blob/master/EventTimer/Doxyfile), which can be used to generate html-referece for public classes and interfaces (defined in the inc-directory), and [doxygeninfo.hh](http://github.com/PerttuP/EventTimer/blob/master/EventTimer/doxygeninfo.hh), which defines the main page for doxygen documentation.

### EventTimer architecture
TODO

### Implementation details
TODO

## EventTimerExample
This subproject, located in the [EventTimerExample](http://github.com/PerttuP/EventTimer/tree/master/EventTimerExample) directory, contains a simple example program on how to instantiate and use the EventTimer component. Purpose of this program is to help users getting started but also to test complete, precompiled EventTimer in practice.

The EventTimerExample project consists of two files: [EventTimerExample.pro](http://github.com/PerttuP/EventTimer/tree/master/EventTimerExample/EventTimerExample.pro) and [main.cc](http://github.com/PerttuP/EventTimer/tree/master/EventTimerExample/main.cc). The program source code is written in main.cc, and linking with EventTimer is done in the project file. Running the example program requires The EventTimer project to be compiled first, and [sqlite](https://www.sqlite.org/) to be installed in the system.

## UnitTests
The UnitTests project is a qt subdirs project that contains all automated tests for EventTimer classes. There are four subprojects: EventTest, DatabaseHandlerTest, DatabaseHandlerBenchmark and EventTimerLogicTest.

### EventTest
The [EventTest](http://github.com/PerttuP/EventTimer/tree/master/UnitTests/EventTest) project is a qt unit test project that implements unit tests for the [EventTimerNS::Event](http://github.com/PerttuP/EventTimer/blob/master/EventTimer/inc/event.hh) class ([implementation](http://github.com/PerttuP/EventTimer/blob/master/EventTimer/src/event.cc)). Tests are implemented using the QTest test framework. All test cases are defined in [tst_eventtest.cc](http://github.com/PerttuP/EventTimer/blob/master/UnitTests/EventTest/tst_eventtest.cc). The unit tests consist of following test cases:

1) constructorTest. This test case tests Event constructor with several different parameters. This method also tests the id and setId methods. This is a  data driven test, and test data (construction parameters) are fetched from the constructorTest_data() QTest data method.

2) isValidTest. This test case tests the Event's isValid method with different combinations of attributes. This test case also tests the setter and getter methods for each event attribute. This is a data driven test, and test data (attribute values) are fetched from the isValidTest_data() data function.

3) copyTest. Tests the copy-method. This is a data driven test, and test data (construction parameters are fetched from the copyTest_data() data function, which reuses test data from construcrorTest. 

### DatabaseHandlerTest
TODO

### DatabaseHandlerBenchmark
TODO

### EventTimerLogicTest
TODO