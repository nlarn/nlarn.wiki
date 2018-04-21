## Debugging ##

### GDB started from Code::Blocks ###

When starting gdb inside Code::Blocks on Linux, somehow the __TERM__ variable is not exported to NLarn. If it is set under *Setting > Environment... > Environment Variables* (TERM=xterm), everything works just fine. The default setting for *Terminal to launch console programs* (__xterm -T $TITLE -e__) works much better than other terminal emulators. 

### Memory Leaks ###

[Valgrind](http://www.valgrind.org/) is the tool of choice when tracking down memory leaks. Unfortunately it does not work on Windows.
When running NLarn under valgrind make sure to disable automatic saving (either by the .ini file setting or by command line switch *-N*) as everything becomes unbearably slow.

To avoid tons of _possibly lost_ reports, disable the GLib slice allocator by setting __G_SLICE=always-malloc__ (see http://el-instalacje.pl/myitcorner.com/?p=196).