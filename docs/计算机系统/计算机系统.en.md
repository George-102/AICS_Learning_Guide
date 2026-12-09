# Computer Systems

Use OSTEP to build a unified perspective on processes, memory, concurrency, and persistence, and to explain why software behaves the way it does.

## Core Questions

Computer systems study how hardware, operating systems, and applications work together. Core questions include how a program becomes a process, how the CPU is shared among multiple tasks, how virtual memory provides isolation, how data is stored across layers, and how systems balance performance against correctness.

Systems competence is more than knowing how to use commands. It means being able to follow a system call or memory access and explain the data structures, state changes, and failure conditions involved.

## Prerequisites

- Proficiency with C, including pointers, structs, memory layout, and the compilation process.
- Basic concepts from computer architecture, assembly, and exception handling.
- Fundamental data structures and algorithms, including the ability to analyze time complexity.
- The ability to compile, debug, and run programs in a Linux or Unix-like environment.
- Basic English technical reading skills.

Processes, threads, virtual memory, and file systems are things the course will help you learn, not prerequisites for starting. A foundation in computer architecture helps with hardware mechanisms, but it need not be a hard requirement for reading the textbook and completing introductory labs.

## How This Specialization Fits

This is a specialization overview, not a repeat of an operating systems course. OSTEP is a suitable common thread for systems knowledge, while xv6, labs, and real projects should deepen your understanding of concrete implementations.

This is an elective path for learners who want to understand performance bottlenecks, containers, databases, compilers, or the mechanisms underlying inference services. It is not directly equivalent to a kernel development role, but it provides a foundation for many kinds of systems work.

## Main Course: Operating Systems: Three Easy Pieces

[Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/) organizes operating systems knowledge around virtualization, concurrency, and persistence. Its strength is presenting the problem a mechanism must solve before discussing policies and implementations, making it well suited to building a holistic view across subsystems.

The book is an important learning resource, but it cannot replace hands-on labs. Reading chapters alone easily creates the illusion that you understand something; only implementation, observation, and debugging expose gaps in understanding.

## Learning Priorities

- Virtualization: processes, address spaces, page tables, context switches, and system calls.
- Concurrency: threads, locks, condition variables, deadlocks, and common synchronization problems.
- Persistence: files, disks, caches, logging, and crash consistency.
- Performance: workloads, caching, scheduling, system overhead, and measurement methods.
- System boundaries: user and kernel modes, exceptions, permissions, and resource reclamation.

## Suggested Order of Action

1. Study virtualization, concurrency, and persistence in order instead of selecting only familiar chapters.
2. After learning each mechanism, test one hypothesis with a small C program or xv6 lab.
3. Learn to use debuggers, performance counters, and logs to locate system behavior.
4. Run concurrent programs repeatedly and stress-test them, recording failure conditions.
5. Read a simplified implementation in a real system and compare the textbook model with engineering constraints.

## Concrete Project

Implement a tested kernel extension on xv6 or a clearly identified teaching system, such as a system call, scheduling statistics, a simple memory access mechanism, or a file system improvement.

The deliverable should include a patch, design explanation, test programs, and failure cases. The explanation must cover invariants, locks and exception paths, compatibility, and verification methods. For concurrency changes, one successful run is not evidence of correctness.

## Perspective in the AI Era

AI can help explain kernel code, generate patches, and construct tests, but systems bugs often depend on precise reasoning about state. The real skill is checking whether generated code violates lock ordering, resource reclamation, error propagation, or crash recovery.

Understanding system layers also helps you evaluate the resource usage, latency, isolation, and cost of AI applications. As models grow larger, scheduling, memory, storage, and networking often become the practical bottlenecks.

## How to Tell Whether This Fits You

- You want to ask which layer's mechanism produces an observed behavior.
- You can accept slower low-level debugging and gather evidence from failures.
- You have a sustained interest in performance, concurrency, and reliability.
- You are willing to read specifications, implementations, and experiment logs together.

## Common Pitfalls

- Memorizing system call names without understanding call paths and state changes.
- Skipping C and computer architecture before copying kernel lab patches.
- Treating locks as a universal answer without analyzing lock ordering and interrupt context.
- Testing only normal paths while ignoring error handling and crash recovery.
- Claiming that a concurrent program is correct based on a single run.

## Official Resources

- [Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/)
