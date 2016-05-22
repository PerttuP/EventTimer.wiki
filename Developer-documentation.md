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
TODO

## UnitTests
The UnitTests project is a qt subdirs project that contains all automated tests for EventTimer classes. There are four subprojects: EventTest, DatabaseHandlerTest, DatabaseHandlerBenchmark and EventTimerLogicTest.

### EventTest
TODO

### DatabaseHandlerTest
TODO

### DatabaseHandlerBenchmark
TODO

### EventTimerLogicTest
TODO