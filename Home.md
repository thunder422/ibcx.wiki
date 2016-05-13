Welcome to the ibcx (Interactive BASIC Compiler - Experimental) wiki!

## Purpose

The Interactive BASIC Compiler Project (IBCP) code has gotten rather complicated. The code probably should be cleaned up (refactored). Also, while there are tests for the IBCP code, the test code is built into the program and activated with special command line options, test input files and expected test results files. This is not ideal and is problematic on Windows, and this is not a good substitute for proper unit tests.

This repository is a test bed for research of some new ideas for the conversion of BASIC code into the internal code. The Test Driven Development (TDD) methodology will be used, which consists of these three simple steps:

1. Develop a test for a new feature (which will initially fail as the feature is not yet implement).
1. Implement enough code to make the test pass.
1. Clean up (refactor) the code (using the passing test to validate the changes).

These steps are repeated as development progresses. This repository will still utilize C++11 and the C++ Standard Library (STL).

## Testing

The [Catch](https://github.com/philsquared/Catch) unit test platform will be used for developing the tests. Catch is easy to use and only consists of a single header file. The programs will be created under CMake and are run with CTest.

## Notes

There will be no blog associated with this project. Details of changes will be put into the commit messages of the repository. The code be posted (as 'official' release as IBCP was to sourceforge) - the code will only be available in this repository, and releases will only be made by tags. The git master/develop/topic branching model used for the IBCP will also be used here.

Additional details about tool setup, building, testing etc. will be included in the repository in the docs folder.

## Status

Work has started on paring numerical constants.  Unlike with IBCP where each component (parser, translator, encoder, recreator, etc.) was implemented independently, all components for numerical constants will be implemented before moving on.

## More Information

* [Tools](Tools) - list of tools being used
* [Building](Building) - details on building
* [Testing](Testing) - details on testing
* [Windows](Windows) - details for development on Windows