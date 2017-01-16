# About

LinkOS is my personal hobby project. It is a small operating system written in C. It uses the base code from [http://wiki.osdev.org](http://wiki.osdev.org).

# How to compile

LinkOS is compiled with a GCC Cross-compiler and uses VirtualBox for emulation

1. Install GCC Cross-compiler following [http://wiki.osdev.org/GCC_Cross-Compiler](http://wiki.osdev.org/GCC_Cross-Compiler) tutorial
2. Check the paths in _compile.sh_ shell script
3. Create new instance in VirtualBox named "LinkOS" and set _$PROJECT_DIR/out/linkos.iso_ as bootable device
4. Run build.sh
