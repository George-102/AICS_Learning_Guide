# Lower Series: A Textbook and Comparison Route through Compiler Principles

Build a model of compiler systems with classic textbooks and compare how different books organize front ends, intermediate representations, code generation, and optimization. This is a theory and comparison route; it does not require completing a second full compiler.

## Route Positioning

A compiler can translate source code into executable form through lexical, syntactic, and semantic analysis, intermediate representation, optimization, and target-code generation. Textbooks differ in how they divide, order, and implement these stages. This route uses comparative reading to explain why a compiler architecture is designed a certain way and what it trades off in error handling, type systems, and runtime support.

If your goal is to build a runnable MiniC compiler by hand, follow the single full implementation route: [PKU MiniC Compiler Practice](PKU-Minic-Compiler-Practice.md). This page uses the official lab documentation only as a case study of stage interfaces and testing strategy; it does not repeat the lab checklist or final implementation requirement.

## Reading Resources

- **Tiger Book:** *Modern Compiler Implementation in C*, useful for seeing how a small compiler is implemented stage by stage.
- **Dragon Book:** *Compilers: Principles, Techniques, & Tools*, useful for systematic accounts of parsing, type checking, runtime support, and optimization.
- **Whale Book:** *Advanced Compiler Design and Implementation*, useful for deeper data-flow analysis, optimization, and advanced design after you have the foundations.
- **Implementation case:** [Official PKU MiniC compiler practice documentation](https://pku-minic.github.io/online-doc/), used to compare stage boundaries and interface constraints in a real teaching project.

You do not need to buy or read all three books at once. Start with a question, then choose the chapters that answer it.

## Prerequisites

- Fluency in C or a similar language, including recursion, pointers, memory, and basic assembly.
- Data structures sufficient to design trees, symbol tables, and intermediate representations.
- Discrete-mathematics foundations in grammars, relations, and proofs.
- An understanding of calling conventions, stack frames, and target-code execution from computer organization.

## Core Questions

| Question | Comparison focus | Expected output |
| --- | --- | --- |
| How are front-end responsibilities divided? | Boundaries among lexical, syntactic, and semantic analysis | A stage input/output diagram |
| What role does the IR play? | Trees, linear IR, control flow, and type information | An IR design comparison |
| Where are errors handled? | Lexical, syntax, type, and runtime errors | An error-location matrix |
| What constrains code generation? | Instruction selection, registers, and calling conventions | A backend constraint checklist |
| Why is an optimization safe? | Data flow, aliasing, effects, and invariants | A before-and-after test plan |

## Recommended Learning Sequence

1. **Draw a general architecture first.** Mark source code, tokens, syntax tree, symbol table, IR, target code, and runtime without rushing into one chapter.
2. **Compare two front-end designs.** Select parsing chapters in the Tiger Book and Dragon Book, comparing recursive descent, predictive parsing, and syntax-tree construction.
3. **Trace one semantic error.** Choose an undeclared variable or type mismatch, record where it is detected, what the diagnostic contains, and how processing recovers.
4. **Compare intermediate representations.** Choose expressions, statements, or functions, and compare how tree-based and linear IR affect later optimization.
5. **Read code generation and runtime support.** Identify how calling conventions, stack frames, registers, and runtime services constrain the backend.
6. **Choose one optimization topic.** Use data-flow or effect analysis to explain why the transformation preserves semantics, then design verification tests.
7. **Return to the MiniC case.** Map official lab stages onto your architecture diagram and record one engineering trade-off visible in the teaching implementation.

## How to Take Reading Notes

For each chapter, record at least four items: the problem the author addresses, key data structures, contracts between stages, and one counterexample or limitation. Do not merely copy definitions; explain in your own words how a different design would make a later stage harder.

## Deliverable

Complete a compiler-architecture comparison report. Choose a small language subset, describe its front end, IR, runtime, and code generation from the perspectives of the Tiger Book and Dragon Book, then identify one engineering trade-off visible in the MiniC teaching implementation.

Include at least an architecture diagram, a stage input-output table, an IR comparison, an error-handling case, a correctness argument for one optimization, and a follow-up reading list. Acceptance depends on explaining design rationale and applicability boundaries, not on finishing an entire compiler.

## Common Pitfalls

- Treating the reading route as a second full implementation route and requiring all MiniC labs again.
- Collecting a reading list without forming an overall model of stages, interfaces, and error handling.
- Treating one book's architecture as the only correct design while ignoring language features and runtime environments.
- Understanding an optimization algorithm without stating the conditions that preserve semantics and the tests that verify them.
- Skipping calling conventions and runtime support, leaving code generation as terminology alone.

## AI-Era Perspective

AI can summarize chapters, generate grammars, traverse code, and propose tests, but compiler design still requires explicit contracts between stages. This route develops comparison and review skills: inspect intermediate representations, type rules, calling conventions, and error boundaries rather than only checking whether “the program produced a result.” These abilities also transfer to static analysis, query planning, language servers, and code transformation tools.

## Related Pages

- [Upper Series: The Design of Programming Languages](part-1-programming-language-design.md)
- [Full PKU MiniC Implementation Route](PKU-Minic-Compiler-Practice.md)
- [Computability Theory](../computational-theory/computational-theory.md)
