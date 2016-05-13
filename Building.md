It is recommended that building be done in a separate build directory.  In-source directory builds are permitted with CMake but are dangerous because it clutters up the source directories with generated build output files that may accidentally be committed to the repository.  Therefore the CMakeLists.txt file for this repository prevents this with a check.  However, it is permitted to build into a sub-directory in the source directory customarily with a name starting with ```build```.  Linux (bash) instructions are here (see the [Windows](../Windows) page for Windows specific build instructions):

Create a build directory:

    cd ibcx
    mkdir build
    cd build

Generate the make files with CMake:

    cmake ..

Build the project:

    make

See [Build Issues](Build-Issues) for possible problems
See [Testing](Testing) for details on running the tests.

***
[Home](../wiki)
