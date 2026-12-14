# Digital Logic and Computer Organization: From Logic Gates to Executable Programs

A path that builds a whole-machine construction perspective with Nand2Tetris, then adds the engineering perspective of processors, memory hierarchies, and performance optimization through CS61C.

## Core Questions

Digital logic and computer organization address three levels of questions: how hardware computes Boolean values, how processors execute instructions, and how programs interact with a machine through memory and I/O. The goal is not to memorize circuit diagrams, but to understand how software conventions map onto hardware structures.

## Prerequisites

- Ability to write simple C programs and understand variables, arrays, functions, and compilation
- Familiarity with binary, logical operations, and elementary Boolean algebra
- Willingness to draw datapaths and trace multi-step state changes
- No prior analog circuits or physical-device course is required

## Learning Sequence

| Order | Course | Main question | Suggested effort |
| --- | --- | --- | --- |
| 1 | [Nand2Tetris](Nand2Tetris.md) | How to build a computer from logic gates | 100–150 hours |
| 2 | [CS61C Computer Organization](CS61C-Computer-Organization.md) | How processors execute instructions efficiently | 100–150 hours |
| 3 | [Operating Systems](../operating-systems/operating-systems.md) | How hardware resources are managed and protected | 80–120 hours |

First complete Nand2Tetris's hardware construction and then study a small compiler, closing the loop across the whole stack. Move on to CS61C afterward, shifting the focus from making the machine work to measuring and improving its performance. These resources offer different perspectives, and one course alone should not be expected to cover everything.

To test your interest first, complete the first two Nand2Tetris stages before deciding whether to continue. Even if your goal is software-oriented, learn at least the processor and memory models, because later systems courses depend directly on these concepts.

## Path One: Nand2Tetris

Nand2Tetris begins with a basic logic gate and progressively constructs combinational logic, sequential logic, registers, memory, a CPU, and assembly language, followed by a VM translator, Jack compiler, and small operating system. Its clear layering lets you verify every stage in a hardware simulator and builds the intuition that a program is one way of organizing hardware behavior.

Its purpose is not rapid mastery of industrial chip design, but walking through the major layers of a computer at a manageable scale. The limitation is that the projects use simplified models and do not cover pipelining, cache coherence, or real manufacturing constraints, so later courses must fill those gaps.

## Path Two: CS61C

CS61B teaches you to organize data; CS61C explains how those data operations happen on a machine. The course covers computer organization, processor design, memory hierarchy, performance, and concurrency, emphasizing evidence from experiments and measurements.

Connect C pointers, arrays, structs, and loops to concrete instructions, address calculations, and cache behavior. Drawing a datapath is not enough; you must also explain why a piece of code becomes faster or slower.

## Deliverable

Write a cross-layer program execution report. Choose a small C program and describe its source code, object code, instruction sequence, register and memory changes, and estimated costs of its main operations.

The report may combine a Nand2Tetris CPU simulator with CS61C performance experiments: first verify functional correctness, then compare the data-access patterns of two implementations. Finish with diagrams and prose that explain the mapping from high-level language to hardware execution rather than merely listing terms.

## Common Pitfalls

- Drawing logic gates without explaining how state is stored or how the clock drives changes.
- Treating Nand2Tetris's simplified CPU as the whole of a real processor.
- Memorizing formulas in CS61C without measuring code or understanding performance bottlenecks.
- Merging computer organization and operating systems into one subject and skipping resource management and protection mechanisms.

## AI-Era Perspective

AI-assisted programming pushes developers toward higher-level abstractions, but performance, memory, and concurrency problems still require explanations from below. Understanding datapaths, storage hierarchies, and instruction costs is necessary to review whether AI-generated code is sound and to describe performance requirements accurately. Hardware models also provide a shared language for parallel computing, compiler optimization, and system security.

## Official Resources

- [Nand2Tetris course homepage](https://www.nand2tetris.org/course)
- [CS61C course homepage](https://cs61c.org/)
