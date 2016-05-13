There is a problem building within QtCreator 4.0.0-rc1 with cmake 2.8.12.2.  When building, if there are any compile errors, they do not show up on the Issues pane.  Earlier versions of QtCreator (3.6.1) do not appear to have this problem.  The problem was found to with the new cmake integration in QtCreator 4, which now runs ```cmake --build``` instead of ```make```, and cmake 2.8.12.2 sends compile output to stdout (QtCreator 4 looks for it in stderr).  This was changed in later versions of cmake (at least 3.4.3+ output to stderr).

This can be make to work with QrCreator 4.0.0-rc1 and cmake 2.8.12.2 by redirecting the cmake output to stderr.  This is accomplished on the _Projects_ page under _Build Steps_ by clicking _Details_ and adding ```1>&2``` to the _Tool arguments:_ field.

***
[Home](../wiki)
