Building nlarn
==============

NLarn is known to build on Linux, *BSD, macOS, and Windows. 

Dependencies
------------

This list is mainly meant as an overview. The operating system specific build instructions explain how to get these.

* A decent C compiler. Development mainly happens with GCC, clang is also known to work.
* [GNU make](http://www.gnu.org/software/make/)
* A curses library that includes the panels library ([Ncurses](http://www.invisible-island.net/ncurses/) and [PDCurses](https://pdcurses.org/)  are known to work)
* [discount](http://www.pell.portland.or.us/~orc/Code/discount/)
* [GLib](http://library.gnome.org/devel/glib/stable/)
* [pkg-config](http://pkgconfig.freedesktop.org)
* [zlib](http://zlib.net/)

Operating System specific build instructions
--------------------------------------------

###  [[Windows]]

### Linux
#### RedHat Family OS (e.g. Fedora):

    sudo dnf install discount make gcc git ncurses-devel glib2-devel zlib-ng-devel
    # When building with SDLPDCURSES=Y
    sudo dnf install SDL2-devel SDL2_ttf-devel

#### Debian Family OS (e.g. Ubuntu):

    sudo apt install discount gcc git libncurses-dev libglib2.0-dev make zlib1g-dev
    # When building with SDLPDCURSES=Y
    sudo apt install libsdl2-dev libsdl2-ttf-dev

### FreeBSD

Install required packages (this list applies to a default FreeBSD 11.2 installation):

    pkg install discount glib git gmake pkgconf

### macOS

Install [Homebrew](https://github.com/mxcl/homebrew/wiki/installation). Installation instructions can be found on the Homebrew page. When homebrew is installed, you can install the required packages:

    brew install discount dylibbundler glib ncurses pkg-config sdl2 sdl2_ttf

### OpenBSD

    pkg_add discount glib2 git gmake

Building
--------

Build the game with _make_ (or _gmake_ on the BSDs).

    make help

explains the available options.
