There is a problem building within QtCreator 4.0.0-rc1 with CMake 2.8.12.2.  When building, if there are any compile errors, they do not show up on the Issues pane.  Earlier versions of QtCreator (3.6.1) do not appear to have this problem.  The problem was found to with the new CMake integration in QtCreator 4.0, which now runs ```cmake --build``` instead of ```make```, and CMake 2.8.12.2 sends compile output to stdout (QtCreator 4 looks for it in stderr).  This was changed in later versions of CMake (at least 3.4.3+ output to stderr).

This can be make to work with QrCreator 4.0.0-rc1 and cmake 2.8.12.2 by redirecting the cmake output to stderr.  This is accomplished on the _Projects_ page under _Build Steps_ by clicking _Details_ and adding ```1>&2``` to the _Tool arguments:_ field.

_Update:_ Apparently QtCreator 4.0 requires CMake 3.0+, which explains why 2.8.12.2 had problems.  Therefore, CMake 3.5.2 (the latest) was installed by building from the source code and will be used from now on.  The above work around is no longer needed.  There was also a problem with the Clean Steps under Projects - the **all** target was selcted instead of the **clean** target.  Not sure if this is a QtCreator problem or a user problem.

***
[Home](../wiki)
