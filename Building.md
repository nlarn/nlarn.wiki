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

On OS X, the interface uses the SDL variant of [PDCurses](http://pdcurses.sourceforge.net/). [Download the source package](http://sourceforge.net/projects/pdcurses/files/pdcurses/3.4/PDCurses-3.4.tar.gz/download) and extract it into a temporary folder of your choice. After building it, copy the static library to _/usr/local/lib_ and the header files to _/usr/local/include_. To avoid a name clash with the NCurses headers that are installed per default, these have to be prefixed with _pd_.

On the terminal:

    cd ~/Downloads
    curl -L -O http://downloads.sourceforge.net/pdcurses/3.4/PDCurses-3.4.tar.gz
    test -d ~/tmp || mkdir ~/tmp
    tar xzf PDCurses-3.4.tar.gz -C ~/tmp
    cd ~/tmp/PDCurses-3.4/sdl1
    make
    cp libpdcurses.a /usr/local/lib
    sed -i.bak -Ee 's/(curses\.h)/pd\1/' ../panel.h
    cp ../panel.h  /usr/local/include/pdpanel.h
    cp ../curses.h  /usr/local/include/pdcurses.h


Now you have got all the tools - goto _Building_ below.

Building
--------

Build the game with _make_ (or _gmake_ on the BSDs).