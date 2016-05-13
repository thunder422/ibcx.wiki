It is recommended that building be done in a separate build directory.  In-source directory builds are permitted with CMake but this is dangerous because it clutters up the source directories and the generated build output files may accidentally be committed to the repository.  Therefore the CMakeLists.txt file for this repository prevents this.  However, it is permitted to build into a sub-directory customarily with a name starting with ```build```. Linux (bash) instructions are here (see the [Windows](../Windows) page for Windows specific instructions):

Create a build directory:

    cd ibcx
    mkdir build
    cd build

Generate the make files with CMake:

    cmake ..

Build the project:

    make

See [Build Issues](../Build-Issues) for possible problems
See [Testing](../Testing) for details on running the tests.

***
[Home](../wiki)