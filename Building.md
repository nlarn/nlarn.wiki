Building nlarn
==============

NLarn is known to build on Linux, *BSD, macOS, and Windows. 

Dependencies
------------

This list is mainly meant as an overview. The operating system specific build instructions explain how to get these.

* A decent C compiler. Development mainly happens with GCC, clang is also known to work.
* [GNU make](http://www.gnu.org/software/make/)
* A curses library that includes the panels library ([Ncurses](http://www.invisible-island.net/ncurses/) and [PDCurses](http://pdcurses.sourceforge.net/)  are known to work)
* [discount](http://www.pell.portland.or.us/~orc/Code/discount/)
* [GLib](http://library.gnome.org/devel/glib/stable/)
* [Lua](http://www.lua.org/)
* [pkg-config](http://pkgconfig.freedesktop.org)
* [zlib](http://zlib.net/)

Operating System specific build instructions
--------------------------------------------

* [[Windows]]

Linux
-----

Install the development packages for

* _glib2_ 
* _ncurses_
* _lua_ (on Debian and derived distributions, e.g. Ubuntu and Mint it is called lua5.3)
* _zlib_
 
Debian 9:

    apt-get install discount gcc git libncurses5-dev liblua5.3-dev libglib2.0-dev make zlib1g-dev  

And continue with _Building_.

FreeBSD
-------

Install required packages (this list applies to a default FreeBSD 11.2 installation):

    pkg install discount glib gmake lua53 pkgconf

And continue with _Building_.

macOS
-----

Install [Homebrew](https://github.com/mxcl/homebrew/wiki/installation). Installation instructions can be found on the Homebrew page. When homebrew is installed, you can install the required packages:

    brew install discount glib lua ncurses pkg-config sdl2 sdl2_ttf

Now you have got all the tools - goto _Building_ below.

Building
--------

Build the game with _make_ (or _gmake_ on the BSDs).

    make help

explains the available options.
