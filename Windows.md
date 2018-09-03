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

When you have a working MSYS2 installation, run the **MSYS2 MSYS2** shell.

Install the required additional packages using pacman:

    pacman -S msys/git msys/make msys/zip \
        mingw32/mingw-w64-i686-discount mingw32/mingw-w64-i686-gcc \
        mingw32/mingw-w64-i686-glib2 mingw32/mingw-w64-i686-lua \
        mingw32/mingw-w64-i686-ncurses mingw32/mingw-w64-i686-nsis \
        mingw32/mingw-w64-i686-pkg-config mingw32/mingw-w64-i686-SDL2 \
        mingw32/mingw-w64-i686-SDL2_ttf mingw32/mingw-w64-i686-zlib

Building
--------

Building is performed from the **MSYS2 MinGW 32-bit** shell.

    make SDLPDCURSES=Y
