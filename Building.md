Building nlarn
==============

NLarn is known to build on Linux, *BSD, Mac OS X, and Windows. 

Dependencies
------------

This list is mainly meant as an overview. The operating system specific build instructions explain how to get these.

* A decent C compiler. Development mainly happens with GCC, clang is also known to work.
* [GNU make](http://www.gnu.org/software/make/)
* A curses library that includes the panels library ([Ncurses](http://www.invisible-island.net/ncurses/) and [PDCurses](http://pdcurses.sourceforge.net/)  are known to work)
* [GLib](http://library.gnome.org/devel/glib/stable/)
* [zlib](http://zlib.net/)
* [Lua](http://www.lua.org/)
* [pkg-config](http://pkgconfig.freedesktop.org)

Operating System specific build instructions
--------------------------------------------

* [[Windows]]

Linux / FreeBSD
---------------

Install the development packages for

* _glib2_ 
* _ncurses_
* _lua_ (on Debian and derived distributions, e.g. Ubuntu and Mint it is called lua5.1)
* _zlib_
 
And continue with _Building_.

MAC OS X
--------

Install [Homebrew](https://github.com/mxcl/homebrew/wiki/installation). It depends on the Command Line Tools for Xcode or Xcode with X11. Installation instructions can be found on the Homebrew page. When homebrew is installed, you can install the required packages _sdl_, _glib_, _lua_ and _pkg-config_.

On the terminal: 

    brew install sdl lua glib pkg-config

Now you have got all the tools - goto _Building_ below.

Building
--------

Build the game with _make_ (or _gmake_ on the BSDs).