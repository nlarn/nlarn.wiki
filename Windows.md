WARNING
=======
**These instructions are extremely outdated and probably don't apply anymore.**

Building NLarn on Windows
=========================

On Windows NLarn builds using [MinGW](http://www.mingw.org/). 

The [Nullsoft Scriptable Install System](http://sourceforge.net/projects/nsis/) is used to generate installation packages.

Installing the MinGW base system
--------------------------------

Download and run the latest version of [mingw-get-inst](https://sourceforge.net/projects/mingw/files/Installer/mingw-get-inst/).

During the step "Select components" add "MSYS Basic System" and "MinGW Developer ToolKit"

Adding required MinGW packages
------------------------------

Once the installation of the minGW base system has completed, run the MinGW shell. You will find it in the programs menu below MinGW.

Welcome to a sane working environment on Windows! Install the required additional packages using mingw-get:

    mingw-get install mingw32-pdcurses mingw32-libpdcurses mingw32-libz msys-unzip msys-zip msys-wget

Installing additional packages
------------------------------

Add [glib and glib-dev](http://ftp.gnome.org/pub/gnome/binaries/win32/glib/) and [pkg-config](http://ftp.gnome.org/pub/gnome/binaries/win32/dependencies/) to your MinGW installation by extracting the appropriate packages to your MinGW root directory: when using the MinGW shell, paste the following lines into the terminal window:


    wget http://ftp.gnome.org/pub/gnome/binaries/win32/glib/2.28/glib_2.28.1-1_win32.zip
    wget http://ftp.gnome.org/pub/gnome/binaries/win32/glib/2.28/glib-dev_2.28.1-1_win32.zip
    wget http://ftp.acc.umu.se/pub/gnome/binaries/win32/dependencies/pkg-config_0.25-1_win32.zip
    wget http://ftp.acc.umu.se/pub/gnome/binaries/win32/dependencies/gettext-runtime-0.17-1.zip
    unzip -d /mingw glib_2.28.1-1_win32.zip
    unzip -d /mingw glib-dev_2.28.1-1_win32.zip
    unzip -d /mingw pkg-config_0.25-1_win32.zip
    unzip -d /mingw gettext-runtime-0.17-1.zip


Now download [the latest Lua 5.1 source package](http://www.lua.org/ftp/) and unpack it. Build it by calling _make mingw_ and install it by copying the following files into these subdirectories below the MinGW folders:

File                                       | Location
-------------------------------------------|----------
_lua.exe_ _luac.exe_                       | bin
_lua.h_ _luaconf.h_ _lualib.h_ _lauxlib.h_ | include
_liblua.a_                                 | lib

To do so, paste the following lines into the MinGW terminal window:

    wget http://www.lua.org/ftp/lua-5.1.4.tar.gz
    tar xvzf lua-5.1.4.tar.gz
    cd lua-5.1.4
    make mingw
    cp src/lua.exe src/luac.exe src/lua51.dll /mingw/bin
    cp src/lua.h src/luaconf.h src/lauxlib.h src/lualib.h /mingw/include
    cp src/liblua.a /mingw/lib
