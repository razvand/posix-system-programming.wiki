# Processes and Users

The goal of the computing system is to run actions as instructed by the user. Instructions are run by the CPU (*Central Processing Unit*) in execution abstractions that we call **processes**. Processes are running programs, i.e. executable code that now uses system resources. Processes hide CPU, memory and complexity from the user. It is the role of the operating system to ensure fair access for all processes to system resources.

In this chapter we delve into key concepts related to processes and process scheduling. We present the POSIX API for working with processes. We look into shell internals: running commands, redirections, pipes, subshells.

goals:
* process API
* monitoring and fine-tuning process resource use: CPU, memory, I/O
* shell internals: starting a process, loading, external/internal commands, redirection

## Contents

running actions, run instructions on CPU, multiple instructions
separation, processes
CPU, memory, I/O abstractions
scheduling processes, priorities, I/O-bound vs CPU-bound
creating and terminating processes
process investigation
shell processes, subshells, foreground, background
redirection

demos:
* monitoring process resources
* using nice to alter process scheduling
* investigating redirection
* internal vs external commands in shell
* redirection, pipes
* environment variables and process starting
* creation of a subshell for shell pipes and (a | b) > f

## Tasks

TODO
