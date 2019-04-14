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

Each process has a virtual address space with memory areas. Some created at load time, others modified at runtime. Show new size of data and bss sections by altering program.

Show virtual address space difference between statically linked and dynamically linked process.

Determine memory area used when using `malloc()`. See altering of memory area. Show `malloc()` internals, call to `sbrk()`.

Call to `mmap()` by `malloc()`.

Use of `mmap()` directly.

Use of `mmap()` for file mapping. Implement `cp` using file mapping.

Use `mprotect()` to make area with shellcode executable and run shellcode.

Use `mlock()` to lock page to main memory. Show new resident set size.

Show buffer overflow not causing seg fault.

## Tasks

When does `malloc()` end execution? Allocate using malloc() on 32 bit system. Allocate using mmap(). Look at process virtual address space using `ps` and `pmap`.

Self modifying code: replace function with another function.

Duration of `malloc()` vs `calloc()`.
