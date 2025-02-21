Building NLarn on Windows
=========================

On Windows NLarn builds using [MinGW](http://www.mingw.org/) hosted in [MSYS2](http://www.msys2.org/). 

The [Nullsoft Scriptable Install System](http://sourceforge.net/projects/nsis/) is used to generate installation packages.

Installing MSYS2
----------------

Download and install [MSYS2](http://www.msys2.org/) and follow the installation instructions.

For convenience reasons, you might want to use your Windows home directory as home directory for MSYS2, too. To achieve that, edit C:\MSYS2\etc\nsswitch.conf and replace the line 

    db_home: cygwin desc

with 

    db_home: windows 

Adding MSYS2/MinGW packages
---------------------------

When you have a working MSYS2 installation, run the **MSYS2 UCRT64** shell.

Install the required additional packages using pacman:

    pacman -S msys/git msys/make msys/zip \
        ucrt64/mingw-w64-ucrt-x86_64-discount \
        ucrt64/mingw-w64-ucrt-x86_64-gcc \
        ucrt64/mingw-w64-ucrt-x86_64-glib2 \
        ucrt64/mingw-w64-ucrt-x86_64-ncurses \ 
        ucrt64/mingw-w64-ucrt-x86_64-nsis \
        ucrt64/mingw-w64-ucrt-x86_64-pkg-config \
        ucrt64/mingw-w64-ucrt-x86_64-SDL2 \
        ucrt64/mingw-w64-ucrt-x86_64-SDL2_ttf \
        ucrt64/mingw-w64-ucrt-x86_64-zlib

Building
--------

Building is performed from the **MSYS2 UCRT64** shell.

    make SDLPDCURSES=Y
