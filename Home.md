Welcome to the ibcx (Incremental BASIC Compiler Experiment) wiki!

## Purpose

The code for Interactive BASIC Compiler Project ([IBCP](../ibcp)) code has become rather complicated. The code probably should be cleaned up (refactored). Also, while there are tests for the IBCP code, the test code is built into the program and activated with special command line options with test input files and expected test results files. This is not ideal and is problematic on Windows, and this is not a substitute for proper unit tests.

This repository is a test bed for research of some new ideas for the conversion of BASIC code into the internal code. The Test Driven Development (TDD) methodology will be used, which consists of these three simple steps:

1. Develop a test for a new feature (which will initially fail as the feature is not yet implement).
1. Implement enough code to make the test pass.
1. Clean up (refactor) the code (using the passing test to validate the changes).

These steps are repeated as development progresses. This repository will still utilize C++11 and the C++ Standard Library (STL).

The initial intention of this repository is to implement a series of classes that will do the underlying work of the interactive BASIC compiler. There will be no executable for a while beyond the unit tests to exercise these classes.

## Testing

The [Catch](https://github.com/philsquared/Catch) unit test platform is being used for developing unit tests. Catch is easy to use and only consists of a single header file. The unit test programs are created under CMake and are run with CTest. Coverage tools are being utilized to insure that 100% of the code is being tested. This will insure that what has been implemented stays working correctly. The unit tests will also provide _active_ documentation.

## Notes

There is no blog associated with this project. Details of changes will be put into the commit messages of the repository. Releases of the code will not be posted as 'official' releases as IBCP was to sourceforge - the code will only be available in this repository, and releases will be made by tags only (for now).

The git master/develop/topic branching model used for IBCP will also be used here. Additional status and details about tool setup, building, testing etc. can be found in the other pages of this wiki (see More Information below).

## Status

The core components (compiler, recreator, and executer) have been implemented with support for numerical constants, simple PRINT command (blank line and a single expression), and the END command.  A small executable has been implemented that will take a BASIC source file, compile it, recreate it if selected, and run it.

Expressions and all of the numerical operators is currently being implemented.  The simple PRINT command implemented will be used for the testing of the expressions (compiling, recreation and execution).  So far, all of the math operators (negation, exponential, multiplication, division, integer division, modulo, addition and subtraction), and comparison operators (less than, greater than, less than or equal, greater than or equal, equal, and not equal) along with the initial implementation of parentheses handling have been implemented.

## More Information

* [Tools](Tools) - list of tools being used
* [Building](Building) - details on building
* [Testing](Testing) - details on testing
* [Coverage](Coverage) - details on code coverage
* [Windows](Windows) - details for development on Windows
