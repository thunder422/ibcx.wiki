Code coverage is a method for insuring that all of the code is coverage by unit tests.  Code coverage is built into GCC and consists of two parts:

1. Compiler options for enabling coverage
1. Library to link into the program

The compiler options necessary to enabled code coverage are `-fprofile-arcs -ftest-coverage`.  The coverage library is `libgcov` that needs to be linked into each program.  This is handled by the main CMakeLists.txt when the IBC_COVERAGE variable is set to true on the `cmake` command line.  The build type must also be `Debug`, which CMakeLists.txt checks for, issuing a warning if it is not.  When coverage is activated, the coverage flags are added to the C++ compiler flags (also would need to be added to the C compiler flags and whatever other languages are being used, but only C++ is being used here).  The `GCOV_LIB` CMake variable is set to the `gcov` library (otherwise it is left empty).  This variable then needs to be added as a target link library for each executable.

###Running

Code coverage works by counting each line that is executed, therefore maintains a list of counters.  These counters need to be reset to zero at the beginning of each coverage run, which is done with the command:

`lcov --directory . --zerocounters`

The above command assumes that the counter files are in the current directory, which is the build directory for the project.  The program(s) are then executed.  For running all of the unit tests, this is done with the command:

`ctest`

Once the program(s) have been run, the counter files are processed to generate the coverage information.  This is done with the command:

`lcov -c -d . -o cov.info`

The coverage data also includes all of the libraries that are called.  This extra data is not necessary, and fortunately it can be filtered out with the command (the quotes are necessary to prevent command line expansion):

`lcov -e cov.info "/home/_user_/_source_/*" -o cov2.info`

Where _user_ is the user's home directory and _source_ is the source directory of the source code (not the build directory).  If the above produces an error (no data found), then the correct directory can be found by doing the command, which will show all of the non-library directories:

`grep ^SF: cov.info | grep -v /usr/include`

Use the common directory for the `lcov` command above, where a particular sub-directory can be specified to reduce the amount coverage data produced (for example, if only interested in a particular sub-directory of the project).

During development, coverage output will be generated repeatedly as development progresses.  By default, when converting the coverage information to HTML, the output files are put into the current (build) directory.  This just creates a cluttered mess in the build directory, so it is best to output into a difference directory.  If this directory is in the home directory, it will be easier to find from the browser when viewing.  The previous directory contents should be first cleared with the command:

`rm -fr ~/Coverage/*`

The coverage information is converted to the HTML report to this directory with the command (the demangle option converts the unreadable mangled C++ function names to readable names found in the source code):

`genhtml --demangle-cpp -o ~/Coverage cov2.info`

For convenience (and repeated runs), the above commands are put into a shell script.

The ~/Coverage/index.html file can now be opened for viewing in an Internet browser.  The main page lists all of the sub-directories.  Clicking one opens up that directory, which will list the source files in that directory along with any sub-directories.  When a source file is opened, the source file is listed with line numbers and line data (execution counts).  Lines with non-zero counts are blue (coverage) and with zero counts are red (not covered).

At the top of each page, there are links to the top level page and the source file's directory page.  On the right side there are line and function counts (hit and total) along with a coverage percentage.  There is a link to _functions_, which shows the execution counts of each function, red if not executed (zero count).