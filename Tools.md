The primary development platform is Linux. The list of tools being used for IBCX are listed here:

* Compiler suite - GCC 4.9
  * Version 4.8 is acceptable (for now)
  * Any 5.x version should also work
* Cross platform build generator - CMake 3.5.2
  * Also contains CTest for running tests
  * Older versions probably will work (2.8 minimum required)
  * CMake 3.0+ required for QtCreator 4.0+
* Testing - Catch 1.5.4
  * Since include header file
  * Integrates nicely with CTest
* Code coverage tools - GCOV 4.9 / LCOV 1.12
  * Part of the GCC compiler suite
  * Separate LCOV package for HTML report generation (with GenHTML)
* Software revision control - git 2.8.2
  * Repository hosted here on [GitHub](../../ibcx)
  * Older versions should work (1.7+, 1.8+ required for QtCreator 4.0+)
* Operating System - Linux Mint 13 KDE LTS
  * Equivalent to Ubuntu 12.04 LTS
  * With [toolchains repostory](http://ppa.launchpad.net/ubuntu-toolchain-r/test/ubuntu/) for newer versions of GCC
  * Will also be tested on Linux Mint 17.3 KDE LTS (equivalent to Ubuntu 14.04 LTS)
  * Windows will be added soon, version(s) to be determined
* Program source editor - VIM 7.4.1816
  * The best source code and general text editor :wink:
  * Any text editor can be used
* Integrated Development Environment - Qt Creator 4.0.0
  * Though Qt is not being used (yet), still a good general IDE
  * For editing (using the included FakeVIM mode)
  * Good support for CMake
  * GUI front-end to the GDB command line debugger
* Qt Cross Platform GUI Toolkit
  * GUI development, but not in the immediate future

***
[Home](../wiki)
