It's simple to compile the source code of mew as it's plain D code and requires no third party libraries or anything.

All you need is a D compiler and then simply pass all the source files from Mew to it.
An example on compiling it would be:

**main.d cargs.d csettings.d ... -m32 out\mew.exe**