# The Linux Architecture

Operating systems are a core part of software.
They act as an intermediary layer between hardware and applications ensuring portability across different hardware components and system integrity.

In this chapter we discuss the common software stack of modern computing systems, focusing on Linux and the interfaces provided to the user and the developer.

After this chapter you will get a better understanding of the need and the roles of operating systems.
Focus is on the user/developer interface with the aim of become a more proficient user of the CLI shell.
You will understand the roles of layers in the software stack and become familiar with the use cases for each programming interface (i.e. API).
Furthermore you will gain system investigation skills such as hardware inspection, process investigation and resource consumption;
these are important in diagnosing problems and identifying bottlenecks.

## Contents

### The Software Stack

A computing system consists of hardware and software.
It takes data as input, processes it, and submits it to an output channel.
Users use applications to benefit from the computing system.
Users must be provided an easy-to-use interface, as suitable as possible for their interests: media, gaming, net surfing, reading.
From the perspective of users, applications must hide the software and hardware behind it.
The rest of the software and hardware take care of this.

#### Hardware

In its simplest form, the hardware designer will provide users with everything they needs: a device (physical component) that encodes the functionality desired by the user.
The hardware interface activates the physical components needed to serve the interests of users.
Such a hardware device only needs the processing circuits and the input / output hardware interface for user interaction.

This form has a major disadvantage: lack of flexibility.
It's a machine that does only one thing.
It cannot be used for anything else.
It is purely hardware / physics.

So it makes sense to use a hardware build that we can use for a larger number of scenarios.
That is, to have different instructions that the hardware can execute;
that is, programs;
that is, software.

#### Software

The software is removable from the hardware.
It can be loaded or unloaded to provide its functionality to the user.
The software is loaded into memory and then runs on the processor.
Memory is often loaded from an external storage device, such as a disk. 

An important feature of the software is reusability.
A software component can be reused as part of a larger software component.
It can be distributed and then linked to other software components for wider functionality.

We call the application a software component that can be used by the user: loaded into the hardware and started, often providing the means of interaction with the user.
It is the equivalent of a `main()` function that is run when the application is loaded.

We call a library a software component that is not used directly by the user but only in conjunction with other software components.
A library is a collection of software components used to link to applications.
A library does not have the equivalent of a `main()` function.

In the simplest form, applications will be loaded in memory and executed.
This raises at least three important topics:

1. Who is in charge of loading applications?
1. How can multiple applications be run? How are hardware resources going to be split and protected among different applications?
1. How can an application run on multiple types of hardware (CPU architectures, network interface cards, disks)?

The answer to these questions in the operating system.

#### Operating System

The operating system is the software component that mediates applications' access to hardware.
Applications use the operating system as a reusable software component to not implement all hardware access software functionalities.

In this way the operating system ensures the portability of applications (hardware abstraction) on different types of hardware.
Applications will implement generic, hardware-independent software components.
Hardware-dependent software components (such as drivers) are implemented by the operating system.

The core of the operating system is called the **kernel**.
Linux is an operating system kernel.
It's the critical component loaded at boot time that's then in charge with providing the required software support to run applications.

### The Shell

The shell is the primary application in an operating system.
It can be graphical or text.
It's used by users to manage other applications: starting, stopping, configuring and using them.

The `SHELL` environment variable points to the current shell.
The process ID is stored in the `$` special variable accessed by the ``$$`` construct.
The current terminal is shown by the `tty` command.
Opening a new shell tab creates a new terminal and a new shell running in that.

`Tab` is used for command completion. `Tab-Tab` is used for multiple options.

We use reverse search to look for previous commands: press `Ctrl-r` then insert text part of a previous command.

Use `Alt+.` for the last argument of the last command.

[Readline](https://tiswww.case.edu/php/chet/readline/rltop.html) is a library for command line editing and moving in the command.

Terminal multiplexers are used to easily create multiple shell sessions, sharing screens and for keep alive remote shell sessions.
`tmux`, `screen` and `byobo` are primary examples.
We show use of terminal multiplexers for local sessions and remote sessions.
`tmux` is configured in `~/.tmux.conf`.

### The Kernel and the Hardware

The core of the operating system is the kernel.
The Linux kernel exposes a configuration and inspection interface in the `procfs` filesystem in Linux, used by process, I/O and memory inspection commands: `ps`, `free`, `top`, `lsof`.
The kernel is configured in `/proc/sys` or by using the `sysctl` command.

There are commands for inspecting the operating system: `uname`, `cat /etc/issue`, `lsb_release -a`, `getconf -a`.

Commands for inspecting hardware and hardware use: `lshw`, `lscpu`, `lspci`, `lsusb`, `lsblk`, `free`, `uptime`, `inxi`.

### System APIs

The specific implementation of the operating system should not concern applications.
That's why the operating system exposes a software interface to applications.
This interface is generic and hides the implementation features that may depend on the hardware.
This interface is usually called the system call interface: system call API.
It describes the appropriate functions / methods and arguments that the operating system exposes to applications.
Such a function is called a **system call**.

In this way, the operating system takes the form of a library, a reusable software component with an interface exposed to applications (system call interface).
The system call interface is used by applications to interact with the hardware.
The operating system mediates access to hardware and ensures the portability of applications for different types of hardware.

However, the functions exposed by the system call interface are not only for the interaction with the hardware.
The operating system provides software services to applications, software services that should otherwise be implemented differently by each application: memory allocation, file system, execution planning, network stack, frequently used data caching.
For this reason, system calls are also called system services because they are functions that require services from the operating system.

The downside is that the system call API is tied to the operating system.
The operating system provides portability across different types of hardware.
But what if we want to provide portability across different OSes?
This is where the standard C library comes into play.

The standard C library is the core software library.
All other applications and libraries depend on it.
The standard C library provides the ANSI/ISO C API, a standard portable API available on all OSes (Windows, Linux).
It has the advantage of portability but doesn't provide all features (i.e. threads, IPC, asynchronous I/O).

In Linux, the system API is closely connected to the POSIX API, a standard API on Unix-like (i.e. POSIX-compliant OSes, a subset of OSes).
POSIX and ANSI C are implemented in the standard C library.

### Tracing

Tracing is used for inspection and for debugging: what happens when a process crashes or blocks.
We can trace applications for calls in the software stack.

`ltrace` is used to detect library calls.
`strace` is used to detect system calls.

## Demos

CLI use, keyboard shortcuts

tmux

Inspecting applications: static analysis, dynamic analysis

We trace a running shell and see what happens when it runs a command.

We show multiple `fopen()` calls and what system calls they make by tracing them using `strace` and `ltrace`: `01-linux-architecture/fopen-perm/`.

We show the correspondence between POSIX API and system API and cases where they don't match: creating a process and a thread: `01-linux-architecture/posix-vs-syscall`.

## Tasks

### System Investigation

We use different commands to discover information about the current system: OS version, hardware / CPU, uptime, logged in, users.

```
lsb_release -a
cat /etc/os-release
cat /etc/issue
uname -a
hostname
arch
lscpu
uptime
who
ps -ef
```

What is the Windows equivalent for finding out the above information?

**TODO**: Use the command below to look for commands showing system information:

```
apropos system | grep -i info
```

What does the command `inxi` do? Run the command with `-v 1`, then with `-v 2`, then with `-v 3` arguments.

What does the command `lslogins` do?

### tmux

Run `tmux` and create three panes.
In one pane run vim, in another one go to the `/etc/` folder and in another start an HTTP server using the command:

```
python -m SimpleHTTPServer
```

Detach from the `tmux` session.
Create a new `tmux` session named `sleep`.
Create two panes, in one pane you start `sleep 100`;
in another you list all processes.

Detach from the `tmux` session named `sleep`.
List all `tmux` sessions;
attach and detach to each of them.

### Application Investigation and Tracing

Static vs dynamic libraries / executables

What does the `system()` invoke?
What does the `sleep()` call invoke?: `01-linux-architecture/syscall-trace`

Tracing a dynamic and static executable with `strace` and `ltrace`: use `01-linux-architecture/ansi-to-posix`: `gcc -static -o ansi-to-posix-static ansi-to-posix.c -I../../util`

Find out page size by using the `getconf` command, the `getconf()` call and the `getpagesize()` calls. What library/system calls are they making? `01-linux-architecture/page-size`

What library call does `printf()` make? (`puts()`): `01-linux-architecture/printf-puts`

### Using System APIs

Convert a program from using ANSI calls to using POSIX API: `01-linux-architecture/ansi-to-posix`.

Convert a program from using POSIX API to directly use system calls (`syscall()`): `01-linux-architecture/posix-to-syscall`
