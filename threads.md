# Threads

Modern computing systems have multiple CPUs/cores. This allows multiple processes to trully run in parallel. Additionally it provides the opportunity for a given action to run in parallel on multiple CPUs. Multithread programs running on multiple cores increase throughput. Even on a single core system, threads allow a simpler programming interface where one thread runs when another thread is blocked waiting for an I/O device.

In this chapter we show use cases of threads and the advantages and disadvantages of using threads and processes. We use the POSIX thread API (pthreads) to demo working with threads. We dicuss caveats of using threads and the requirements (and issues) for using synchronization primitives.

goals:
* use cases of threads, caveats of using threads
* using POSIX thread API
* understanding synchronization concepts and synchronization API

## Contents

multi processor systems, multiple actions or one action on multiple cores
multiple process vs multiple threads
sharing memory, separate stacks, per-thread data (TLS)
POSIX threads API, inspecting threads
race conditions, thread safety, reentrancy, synchronization

demos:
* show update of address space when creating new thread
* variable update difference between threads and processes
* run processes and run threads on multi-core, see duration
* show modification of stack value in thread
* show use of `__thread`
* show user space vs kernel space implementation
* show problem with thread unsafe functions
* run ffmpeg with libx264

## Tasks

* find limitation of number of threads
