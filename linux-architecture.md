# Linux Architecture

Operating systems are a core part of software. They act as an intermediary layer between hardware and applications ensuring portability across different hardware components and system integrity. In this chapter we discuss the common software stack of modern computing systems, focusing on Linux and the interfaces provided to the user and the developer.

goals:
* understand need and role of operating system
* proficient use of CLI
* understand programming layers and use cases
* investigation skills (platform-independent)

## Contents

computing systems, operating systems CPU, memory, I/O
portability, security, interfacing overhead
user, shell, interface
CLI, terminals, shell features (completion, history), terminal multiplexers system call interface, library interface
API and ABI
ANSI C API, POSIX API, Windows API (Win32, Win64)
system call tracing
kernel configuration: command line, sysctl, virtual filesystems

demos:
* shell + terminals, tty, shell tabs
* shell features: command completion, command line editing, command history
* tracing library calls and system calls, tracing live processes (shell)
* open file in ANSI C vs POSIX API
* write using printf vs using write()
* show kernel parameters, sysctl, /proc/

## Tasks

TODO
