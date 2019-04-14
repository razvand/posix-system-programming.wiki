# Memory Management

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
