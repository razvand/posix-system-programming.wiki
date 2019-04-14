# Linux Development Environment

Creating new software requires development tools such as editors, compilers and debuggers. Operating systems provide such tools, often in the form of SDKs (software development kits). An SDK provides libraries and frameworks, compilers, build automation tools to the developer. In Linux it's common for these tools to come in separate packages; however there are meta-packages (such as `build-essential` on Debian) that combine common development tools and allow an *install all at once* functionality.

In this chapter we present the essential toolchain provided by Linux to developers. We focus on the C development environment: GCC, GDB, editors, profilers, libraries, static checkers. We introduce the POSIX API, the common interface offered by most flavours of UNIX.

goals:
* proficient use of development tools
* knowledge on fixing common build/development issues

## Contents

source code to process: compiler, assembler, linker, loader
C/C++, GCC, Clang
build automation, Makefile
libraries, static vs shared libraries, static vs dynamic linking debugging, segmentation fault, breakpoint, backtrace, GDB, valgrind static and dynamic checkers, fuzzers
profiling, instrumentation vs sampling cross compiling

demos:
* all phases in building process
* all phases in Makefile
* static linking vs dinamic linking, using pmap
* investigating dynamic executables
* using GDB to detect crash instruction
* using perf and gprof to profile: row major, column major
* compile and run on ARM

## Tasks

TODO
