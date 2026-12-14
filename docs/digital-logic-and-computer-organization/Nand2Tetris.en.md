# Nand2Tetris: Building a Computer from Logic Gates

A 12-project course that starts with basic logic gates and builds a CPU, assembler, VM translator, Jack compiler, and small operating system.

## Course Overview

- **Source:** Nand2Tetris open course project
- **Prerequisites:** Basic programming ability, binary, and Boolean operations; no electronics background is required
- **Programming languages:** HDL, followed by assembly and the Jack language
- **Language of instruction:** English materials
- **Difficulty:** Intermediate
- **Estimated effort:** 100–150 hours according to this guide, including debugging the 12 official projects
- **Format:** Project documentation, hardware simulators, and layer-by-layer implementation

## Course Positioning

Nand2Tetris's central idea is to remove abstractions from the bottom up. Starting with a NAND gate, you progressively build logic gates, combinational and sequential circuits, memory, a processor, an assembler, a VM translator, a Jack compiler, and an operating system. Each layer depends only on completed lower layers, making it clear how a simplified computer emerges from simple rules.

The course is especially suited to people who can program but do not understand how programs become hardware actions. You do not need to solder physical circuits; HDL and simulators let you verify designs. The course does not aim at industrial chip scale, but preserves the central tensions of computer architecture. Its models are simplified, so pipelining, caches, interrupts, and real instruction-set architectures require follow-up study.

The experience is closer to continuously assembling a machine than watching a collection of independent lectures. When a chip fails, you must trace inputs, combinational logic, state, and the clock layer by layer. Keep tests and explanations for every layer so that later projects remain diagnosable.

## Learning Objectives

After completing the course, you should be able to:

- Design simple combinational logic using Boolean algebra and truth tables.
- Distinguish combinational from sequential logic and explain how registers store state.
- Build multiplexers, decoders, adders, and memory.
- Design a simple CPU that executes a specified instruction set.
- Translate assembly programs into machine code and handle symbols and jumps.
- Implement VM stack arithmetic and program-control translation.
- Implement syntax analysis and code generation for Jack.
- Handle memory, mathematics, strings, screen output, keyboard input, and system calls in the Jack operating-system projects.
- Test modules across layers with simulators and identify the abstraction level where an error originates.

## Core Stages

| Project | Implementation | Key check |
| --- | --- | --- |
| 1 | Boolean Logic | Truth tables and elementary logic gates |
| 2 | Boolean Arithmetic | Adders, the ALU, and signed representations |
| 3 | Memory | Registers, RAM, and counters |
| 4 | Machine Language | Instruction formats and machine-language programs |
| 5 | Computer Architecture | Instruction decoding, datapath, and control signals |
| 6 | Assembler | Binary conversion, symbol resolution, and jump addresses |
| 7 | VM I: Stack Arithmetic | Stack arithmetic and memory-segment access |
| 8 | VM II: Program Control | Branching, functions, and return control flow |
| 9 | High-Level Language | Understanding Jack and writing high-level programs |
| 10 | Compiler I: Parsing | Jack syntax analysis and syntax trees |
| 11 | Compiler II: Code Generation | VM code generation and compiler tests |
| 12 | Operating System | Jack OS, memory management, I/O, and system services |

## Learning Recommendations

1. **Complete the truth table before writing HDL.** Specify inputs, outputs, and state so that you are not guessing at circuits while editing code.
2. **Use only the interfaces of completed lower layers.** Do not bypass a lower module to pass a test, because doing so breaks the bottom-up learning chain.
3. **Prepare a minimal test for every chip.** Start with a single input combination, then cover boundaries and consecutive state changes.
4. **Save signal traces and error logs.** Record expected values, actual values, and the first signal where they diverge.
5. **Advance through the translators in order.** Resolve addresses and symbols in the assembler first; handle stack arithmetic in the VM translator before adding program control, function calls, and returns.
6. **Accept the compiler and operating system separately.** Finish parsing before code generation; test the OS project item by item across memory, mathematics, strings, screen, keyboard, and system services.

## Deliverable

Complete all 12 official Nand2Tetris projects and submit a one-page architecture description. Include a hardware block diagram, the instruction set, memory map, CPU execution cycle, and the interfaces among the assembler, VM translator, Jack compiler, and operating system.

For verification, start with a Jack program and show its compilation to VM code, translation to machine code, loading, and execution. Trace the datapath for one instruction. Also run the OS project's system-service tests to check memory, I/O, and system calls. You do not need to design a new instruction set, but you must explain why the modules connect as they do.

## Common Pitfalls

- Treating the course as HDL syntax practice without building relationships between layers.
- Copying large implementations without being able to explain control signals and state updates.
- Moving to the compiler before the CPU is stable, causing cross-layer errors to appear together.
- Ignoring symbolic addresses and instruction encoding, causing even simple programs to jump incorrectly.
- Assuming that completing the projects means mastering real processors and overlooking pipelining and the memory hierarchy.

## AI-Era Perspective

Generative tools can help write HDL, assemblers, and tests, but cross-layer systems most need traceable causal chains. Nand2Tetris develops the ability to determine whether an error comes from logic design, instruction encoding, or code generation. This way of reasoning, from specification to implementation to execution evidence, is an important foundation for reviewing complex AI-generated systems.

## Official Resources

- [Nand2Tetris course homepage](https://www.nand2tetris.org/course): The official 12 projects, project materials, simulators, and software downloads

## Next Steps

- [CS61C Computer Organization](CS61C-Computer-Organization.md)
- [Operating Systems](../operating-systems/operating-systems.md)
- [Compiler Principles and Programming Languages](../compilers-and-programming-languages/PKU-Minic-Compiler-Practice.md)
