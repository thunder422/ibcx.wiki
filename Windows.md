### Tools Installation
The tools needed are:

- Git (64-bit version)
- CMake
- MinGW-W64

##### Running
Run the MingGW-W64 terminal.  From the Start screen, select all apps (down arrow on the bottom left of the screen).  Slide over to MinGW-W64 project and select Run terminal (for convenience, Pin to start).

With Classic Menu or similar installed, select start, Programs, MinGW-W64 project, x86_64-5.3.0-posix-seh-rt-v4-rev0, Run terminal.

#### Windows 10
As noted below, the former Windows 8.1 machine was upgraded to Windows 10.  The tools listed above were first uninstalled from Window 8.1 before upgrading to Windows 10, and then the latest versions were reinstalled after the upgrade.  The procedure in the next paragraph can probably followed for Windows 8.1 instead of those under the Windows 8.1 section below.

Install Git (```Git-2.9.0-64-bit.exe```) by selecting all defaults at the prompts.  Install CMake (```cmake-3.5.2-win32-x86.msi```).  At the Install Options screen, select either of the Add CMake to the system PATH options.  Select defaults for the rest of the prompts.  Install MinGW-W64 (```mingw-w64-install.exe```), select the Version (5.3.0 was the latest), select 64-bit Architecture (x86_64), and then Next several times until installation begins.

##### Running
From the start menu under M, click on MinGW-W64 project and then Run terminal.  Select Pin to start if desired.

#### Building
Clone the repository:

```
git clone https://github.com/thunder422/ibcx.git
```

Make a build directory, build and test the project:

```
cd ibcx
md build
cd build
cmake -G "MinGW Makefiles" ..
cmake --build . --target all
ctest
```

This can also be done from the regular command prompt, but first ```C:\Program Files\mingw-w64\x86_64-5.3.0-posix-seh-rt_v4-rev0\mingw64\bin``` must be in the Path environment variable or it won't be able to find the compiler tools (the MinGW-W64 project Run terminal does this for you).

_Windows 7 instructions coming soon._

#### Windows 8.1
This procedure was used on Windows 8.1.  The version mentioned were the latest when these were installed.  The particular machine has since be upgraded to Windows 10, so testing on Windows 8.1 will no longer be performed.

Install Git (```Git-2.8.4-64-bit.exe```) by selecting all defaults at the prompts.  Install CMake (```cmake-3.5.2-win32-x86.msi```) by selecting all defaults at the prompts.  Install MinGW-W64 (```mingw-w64-install.exe```), select the Version (5.3.0 was the latest), select Architecture (x86_64), and then Next several times until installation begins.

The system environment path needs to be set so that the various utilities can be found.  Open Windows Explorer and right-click on This PC and select Properties.  Select Advanced system settings, Advanced tab, Environment Variables, and under System variables, find and select Path and then Edit...  Make sure that ```;C:\Program Files\Git\cmd;C:\Program Files (x86)\CMake\bin``` is added to the path.  Finally OK out.

#### Windows-XP

Using Windows-XP is a bit more fickle (probably due to its age).  The same Git and CMake program are installed, however, the mingw-32 programs was installed instead.  The procedure for the mingw-32 installation is a bit more complex (and will not be covered here, except to say the GCC 4.9.3 was the version installed).

##### Building
Building on Windows-XP requires the use of the MSYS shell that is installed with mingw-32.  The command prompt cannot be used.  Again, the paths of the tools need to be added to the system path environment variable.  Right-click on My Computer (starting Windows Explorer if this is not on the desktop) and select Properties.  Select the Advanced and then Environment Variables.  Under System variables, find and select Path, and make sure that ```;C:\Program Files\CMake\bin;C:\Program Files\Git\cmd;C:\MinGW\bin``` is added to the path.

After starting the MSYS shell, clone the repository:

```
git clone https://github.com/thunder422/ibcx.git
```

Make a build directory, build and test the project:

```
cd ibcx
mkdir ibcx
cd build
cmake -G "MSYS Makefiles" ..
cmake --build . --target all
ctest
```

***
[Home](../wiki)
