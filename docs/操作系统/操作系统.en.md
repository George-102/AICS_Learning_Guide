# Operating Systems: How Programs Share and Manage a Computer

A MIT 6.1810 and xv6 lab path for understanding operating-system kernels through processes, memory, and file systems.

## Core Questions

An operating system sits between applications and hardware. It must answer how multiple programs take turns running, how memory is isolated and allocated on demand, how files and devices receive a uniform interface, why system calls can fail, and how performance and correctness can hold at the same time.

## Prerequisites

- Fluency in C, including pointers, structs, and memory layout
- Basic concepts of processes, threads, virtual memory, and files
- CS61C or equivalent computer-organization training is recommended
- Ability to compile and debug in a Unix-like environment and read English documentation

## Learning Sequence

| Order | Content | Key question | Suggested effort |
| --- | --- | --- | --- |
| 1 | [MIT 6.1810 Operating System Engineering](MIT6.1810-Operating-System-Engineering.md) | How to implement a teaching kernel | 100–150 hours |
| 2 | Related xv6 labs | How to modify and verify system mechanisms | Progress with the course projects |
| 3 | Databases and networking | How to build upper-layer system services | 80–140 hours each |

Understand system calls and the kernel boundary first, then use xv6 modifications to learn specific mechanisms. Do not reduce the course to command usage: `ps`, `top`, and file permissions are observation windows, but the real goal is to explain which kernel data structures and algorithms produce the observations.

## Course Positioning

MIT 6.1810 organizes operating-system engineering practice around xv6. This small teaching OS is short enough to read but retains the core problems of processes, virtual memory, traps, interrupts, file systems, device drivers, and concurrency. Unlike reading a textbook alone, the labs require you to change kernel behavior directly and take responsibility for correctness.

The path suits developers who want to understand the system below their applications. It does not cover the full scale of industrial operating systems or automatically confer driver-development or kernel-tuning expertise. Your results should take the form of mechanism explanations, code changes, and repeatable experiments rather than a count of commands run.

## Key Skills

- Explain transitions between user and kernel mode and how system-call arguments and return values are passed
- Trace process creation, scheduling, waiting, exit, and resource reclamation
- Use page tables to explain virtual-to-physical address mapping and isolation
- Analyze concurrency risks involving locks, condition variables, and interrupt context
- Explain the basic relationships among file descriptors, inodes, directories, and crash recovery
- Design concurrency and boundary tests and diagnose hard-to-reproduce kernel errors

## Deliverable

Implement a tested kernel extension in xv6, such as a new system call, scheduler statistics, or a simple user-memory access mechanism. Submit a patch, design explanation, test program, and analysis of failing cases.

The explanation should cover the trigger path, affected data structures, locking and exception handling, compatibility, and test coverage. For concurrency projects, record repeated runs or stress-test results rather than treating one success as proof that no race exists. If you implement failure recovery, explain which invariants must survive a power loss or abnormal interruption.

## Common Pitfalls

- Observing system behavior without reading the code and data structures that cause it
- Skipping C and computer-organization foundations and copying lab patches directly
- Treating locks as a universal solution without analyzing lock order, critical sections, and interrupt context
- Ignoring error paths and testing only successful system calls
- Making changes in several places before running anything, making regressions impossible to locate

## AI-Era Perspective

AI-assisted development can explain kernel code, generate patches, and construct tests, but concurrency bugs often require precise state reasoning. Operating-system study builds an understanding of system boundaries, invariants, and failure models so that developers can review suggestions instead of accepting them blindly. It also underpins containers, virtualization, database storage, and resource management for inference services.

## Official Resources

- [MIT 6.1810 Spring 2024 archived course homepage](https://pdos.csail.mit.edu/6.1810/2024/)
- [xv6 RISC-V book](https://mit-pdos.github.io/xv6-riscv-book/)
