# Memory Management

Code and instructions are stored in the main memory where they are read from, written to or executed by the CPU in the form of processes. Processes allocate and deallocate memory by invoking the operating system. Operating systems make sure the memory of each process is isolated to prevent information leaks and memory corruption. Each process is provided with a virtual address space.

In this chapter we show the high-level and low-level interface for allocating and deallocating memory. We talk about memory areas in the virtual process address space and how allocation occurs in each of them. We discuss valid and invalid memory accesses and best practices in developing memory safe programs.

goals:
* working with memory: allocate, deallocate, access
* knowing role and specifics of memory areas in virtual process address space
* memory access issues, memory corruption

## Contents

instructions and data need to be stored
physical memory split in pages
virtual memory, virtual address space for each process
memory zones: executable, dynamic, access permissions
allocating / deallocating memory
memory accesses, out of bounds accesses, buffer overflows
memory mapping, file mapping

demos:
* show process virtual address space
* allocate memory with malloc: show internals: strace, memory mapping update
* show buffer overflow not causing a segmentation fault
* map file and read/write to it
* using mprotect() to make memory executable
* using mlock() to lock pages (prevent swapping)

## Tasks

TODO
