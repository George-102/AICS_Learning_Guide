# How a Computer Works: An Optional Reading Route

Build an overall conceptual framework with *How a Computer Works*, then verify selected ideas through a small number of Nand2Tetris hardware projects. This is a book-centered reading route; it does not require all 12 official projects.

## Resource Roles

- **Primary resource:** [Douban page for 《计算机是怎样跑起来的》](https://book.douban.com/subject/26397183/). This entry preserves the book link only; it does not summarize an unverified edition, table of contents, or the author's arguments.
- **Optional practical supplement:** [Official Nand2Tetris course](https://www.nand2tetris.org/course). Select only projects 1–5 to verify logic, arithmetic, memory, machine language, and basic CPU concepts.
- **Prerequisites:** Basic programming, binary, and Boolean operations. No electronics background is required.
- **Suggested approach:** Read chapter by chapter while recording questions, then choose one small experiment for each core concept. The time required depends on reading speed and debugging experience.
- **Route boundary:** If your goal is to implement a complete CPU, assembler, VM translator, Jack compiler, and operating system, follow the [full Nand2Tetris project route](Nand2Tetris.md).

## Why Combine Reading with a Small Amount of Practice

The book is useful for building a conceptual framework; a few projects expose gaps in understanding. When you only read, statements such as “registers store state” or “an instruction selects memory” can remain familiar terminology. Implementing a minimal circuit brings concrete problems such as truth tables, state updates, and control signals. Using the two approaches to correct each other is more valuable than chasing project count.

This route does not treat Nand2Tetris as a second complete course. Projects 6–12, which cover assemblers, compilers, and operating systems, belong to the full implementation route. The reading route requires only that you explain the key hardware abstractions and locate later abstractions in the stack.

## Learning Sequence

1. **Build a question list.** While reading, record questions such as “Where do programs come from?”, “How does an instruction select memory?”, and “How does a CPU execute in cycles?” Do not rush to memorize terminology.
2. **Run a minimal compiler.** Prepare the software tools using the official materials and confirm that a simple program can travel from source code to a running result.
3. **Verify logic and arithmetic.** Select projects 1–2, check logic gates, adders, and the ALU with truth tables, and save expected and actual values.
4. **Verify memory and instructions.** Select projects 3–4 and examine the relationships among registers, RAM, counters, and machine instructions.
5. **Connect the CPU abstraction.** Select project 5, connect instruction decoding, the datapath, and control signals, then trace one instruction through execution.
6. **Return to the book and revise the model.** Compare experimental conclusions with reading notes, marking simplifications, unverified claims, and questions that require further study.

## Reading Notes Template

For each chapter, record only three things: the core concept, one concrete example, and one boundary that remains unclear. Example:

| Chapter topic | My explanation | How I verified it | Open question |
| --- | --- | --- | --- |
| Registers and memory | A clock preserves the current state | Minimal register test in project 3 | How does the memory hierarchy differ in a real CPU? |
| Machine instructions | The opcode determines the action; the address determines the operand | Minimal program in project 4 | How do addressing modes extend this model? |
| CPU execution cycle | Fetch, decode, execute, write back | Single-instruction trace in project 5 | How does pipelining change execution order? |

## Verification Records for Each Layer

For every selected project, save a design explanation, minimal tests, failing examples, and a record of at least one fix. When something fails, start with inputs, logic, state, clocks, and module interfaces. “The simulator result is wrong” is not a sufficient explanation.

## Deliverable

Submit a reading-notes package and records for selected projects 1–5. Include a concept map from source code to the CPU, at least three reading notes corrected or confirmed by experiments, an execution trace for one minimal CPU project, and a follow-up study list. Acceptance depends not on project count but on explaining the relationships among registers, machine instructions, the datapath, and control signals.

## Common Pitfalls

- Treating reading progress as evidence of understanding without running any minimal experiment.
- Continuing through projects 6–12 merely to “finish the course,” duplicating the full implementation route.
- Copying chip implementations without explaining why control signals connect as they do.
- Equating the teaching model with a real computer while ignoring the memory hierarchy and instruction-set differences.
- Bypassing lower-layer interfaces to pass tests and breaking the bottom-up dependency chain.

## AI-Era Perspective

Generative tools can help explain concepts, write hardware descriptions, and generate tests, but cross-layer systems still need traceable causal chains. Inspect intermediate representations, instruction encoding, and error boundaries rather than merely confirming that “the program produced a result.” This reasoning from specification to implementation to execution evidence also underpins the review of complex generated systems.

## Related Pages

- [Digital Logic](digital-logic.md)
- [Full Nand2Tetris Project Route](Nand2Tetris.md)
- [CS61C Computer Organization](CS61C-Computer-Organization.md)
