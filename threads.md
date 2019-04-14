# Threads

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
