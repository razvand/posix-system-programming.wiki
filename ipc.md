# Inter-Process Communication

Processes interact with the user and with processes on the same system or on different systems. This is part of the "do one thing do one thing well" philosophy. It is required for isolating resources but providing interaction, a solution to limitations in system resources (distributing resource use), and making sure different parties are able to communicate. Inter-process communication (IPC) defines the mechanisms provided by the system to allow process interaction. This may come in the form of shared memory or message passing mechanisms.

In this chapter we present the main IPC mechanism in operating systems. We discuss the POSIX shared memory API, UNIX and network sockets, pipes.

goals:
* use case of IPCs, IPC types
* IPC APIs

## Contents

process IPC: message based vs memory based
message queues APIs
pipes, FIFOs, sockets
synchronization, file locking

demos:
* remind demo on pipes, limitation of pipe
* investigating UNIX sockets for system processes
* demo on using UNIX sockets
* demo on using network sockets
* using file locking to synchronize processes
* using shared memory
* OpenMP demo

## Tasks

TODO
