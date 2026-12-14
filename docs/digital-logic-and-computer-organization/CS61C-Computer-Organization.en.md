# CS61C Computer Organization: From C Programs to Processors and Memory Systems

A Berkeley CS61C course connecting high-level languages, machine instructions, processor datapaths, memory hierarchies, and performance measurement.

## Course Overview

- **Source:** UC Berkeley, CS61C Great Ideas in Computer Architecture
- **Prerequisites:** C, pointers and structs, and basic data structures; familiarity with logic gates is recommended
- **Programming languages:** C and RISC-V assembly
- **Language of instruction:** English lectures and lab materials
- **Difficulty:** Intermediate to advanced
- **Estimated effort:** 100–150 hours according to this guide, including labs and projects
- **Format:** Concept lectures, instruction experiments, processor design, and performance analysis

## Course Positioning

CS61C examines how programs are represented and executed on a machine. Starting from data representation and machine instructions, it moves into processor design, memory hierarchy, performance optimization, and parallel computing. Compared with Nand2Tetris's simplified bottom-up path, it places greater emphasis on engineering trade-offs in modern computer architecture.

The course uses C code as an observation window. Why are arrays stored contiguously? Why do structs require alignment? Why are loops affected by caches? Why do function calls need a stack? These questions can be answered through instructions and hardware structures. Memorizing RISC-V instructions is not enough; learners must write assembly by hand, analyze datapaths, and explain performance experiments.

The course does not aim to design a complete operating system or a production chip. It provides a middle-layer perspective: unlike Nand2Tetris, it does not build a simplified whole machine from scratch; unlike application development, it does not stop at high-level interfaces. Completing it before operating systems makes the hardware foundations of processes, virtual memory, and I/O easier to understand.

## Learning Objectives

After completing the course, you should be able to:

- Explain the basic rules of two's-complement representation, floating-point representation, and memory alignment.
- Read and write RISC-V assembly and understand calling conventions and stack frames.
- Map simple C statements and functions to machine instructions.
- Design the datapath and control signals of a single-cycle processor.
- Explain how cache mapping, replacement, and locality affect performance.
- Compare implementations using benchmarks, counters, or simple models.
- Identify the basic differences among instruction-level, thread-level, and data parallelism.

## Core Modules

| Module | Focus | Inspectable artifact |
| --- | --- | --- |
| Data and C | Representation, alignment, pointers, structs | Memory-layout diagram |
| Assembly and calls | RISC-V, procedure calls, the stack | Handwritten assembly function |
| Processors | Datapath, control, exception entry | Single-cycle CPU |
| Memory hierarchy | Caches, locality, virtual addresses | Cache-access trace |
| Performance and parallelism | Benchmarks, pipelining, multicore concepts | Optimization experiment report |

## Learning Recommendations

1. **Learn a minimal RISC-V instruction set first.** Focus on loads, stores, arithmetic, branches, and calls rather than memorizing the full instruction table.
2. **Trace machine behavior for every C statement.** Write the corresponding instructions, register changes, and memory accesses.
3. **Draw processor datapaths by hand.** Put instruction fields, control signals, and execution steps on the same diagram.
4. **Answer five questions in each cache analysis.** How is the address divided? Did it hit? What was replaced? What was saved? How was the result verified?
5. **Fix the benchmark environment.** Record the compiler, input size, repetition count, and timing method rather than drawing conclusions from one run.
6. **Compare with Nand2Tetris.** Identify which structures are the same and which modern features have been simplified or omitted.

## Deliverable

Run a C performance and memory-access experiment. Choose array traversal, matrix processing, or a simple image transform, implement at least two data-access strategies, measure runtime, and analyze cache locality.

The report should include source code, compilation flags, data sizes, repeated measurements, and a diagram of memory-access patterns. As an extension, write RISC-V assembly for a key loop and explain how the instruction count changes after optimization. The acceptance criterion is not a fixed speedup, but whether the measurements and architectural principles support your conclusions.

## Common Pitfalls

- Memorizing instruction encodings without connecting instructions to datapaths.
- Treating cache-hit rate as the only performance factor while ignoring computation, memory latency, and parallelism.
- Skipping pre-optimization measurements and showing only the best post-optimization result.
- Treating a single-cycle processor as a real modern CPU while ignoring pipelining and complex memory systems.
- Skipping calling conventions and stack frames, leaving assembly and C functions unable to cooperate correctly.

## AI-Era Perspective

AI can generate assembly, optimization suggestions, and benchmark code, but it cannot replace a concrete explanation of hardware behavior. CS61C trains learners to turn performance questions into measurable hypotheses and judge whether generated code adds unnecessary memory traffic, computation, or concurrency overhead. These skills matter equally for model inference, data processing, and high-performance computing.

## Official Resources

- [CS61C course homepage](https://cs61c.org/): The current term's course information, notes, discussions, and lab schedule

## Next Steps

- [Nand2Tetris](Nand2Tetris.md)
- [MIT 6.1810 Operating System Engineering](../operating-systems/MIT6.1810-Operating-System-Engineering.md)
- [Compiler Principles and Programming Languages](../compilers-and-programming-languages/PKU-Minic-Compiler-Practice.md)
