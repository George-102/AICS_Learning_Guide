# Upper Series: The Design of Programming Languages

Use Brown CSCI 1730 and the free PLAI textbook to understand programming languages through paradigms, semantics, interpreters, types, and language design.

## Course Positioning

This course is not about learning more syntax. It asks why languages are designed as they are. Starting from different programming paradigms, you will connect operational semantics, functions and recursion, environments and closures, type systems, and language implementation. The goal is to explain how a program behaves and make justified design decisions for a small language.

## Official Resources

- [Brown CSCI 1730 course homepage](https://cs.brown.edu/courses/csci1730/): The entry point for schedules, teaching materials, and assessment requirements.
- [Programming Languages: Application and Interpretation (PLAI), a free textbook](https://cs.brown.edu/courses/cs173/2012/book/): Open reading material associated with the course for language concepts and interpreter implementation.

Course pages may change by semester. Follow the current official page for teaching order and assignments. This guide provides a study sequence, not reproductions of slides or answers.

## Audience and Prerequisites

This guide is for learners who can already write and debug small programs. You should be comfortable with recursion, data structures, functions, and scope, and willing to implement an interpreter in the language required by the course. Complete an introductory programming course first; discrete mathematics training in relations and proofs is also useful.

## Core Topics

1. **Programming paradigms:** Compare how imperative, functional, and object-oriented approaches organize computation, focusing on state, abstraction, and reuse rather than labels.
2. **Semantics:** Distinguish what a program appears to do from what formal rules specify, and learn to explain expression evaluation through derivation steps.
3. **Interpretation and implementation:** Begin with a direct evaluator, then study environments, closures, calling conventions, and the boundary between syntax and semantics.
4. **Types:** Examine how types constrain programs, express interfaces, and reveal errors, along with trade-offs between static and dynamic checking.
5. **Language design:** For a clear audience and problem, choose syntax, semantics, type rules, and error reporting, and explain what you excluded.

## Learning Recommendations

1. **Predict behavior first.** Before running code, describe how the expression evaluates, what variables refer to, and why the result appears.
2. **Turn semantic rules into small examples.** Give every rule at least one normal example and one counterexample, and check that the interpreter behaves consistently.
3. **Start with a minimal language.** Support numbers, variables, conditionals, and functions before adding recursion, closures, assignment, or types.
4. **Keep failing tests.** Test syntax errors, unbound variables, type mismatches, and runtime errors separately instead of checking only valid programs.
5. **Make a small design decision.** Explain whether to introduce a feature by listing user benefit, implementation cost, and semantic consequences.
6. **Return to a real language.** Use a course concept to explain behavior in a language you know, comparing the teaching language with industrial languages.

## Deliverable

Implement a small interpreter supporting expression evaluation, variable binding, conditionals, functions, and recursion, together with semantic tests. Add a two-page language design explanation covering target users, core abstractions, type strategy, error handling, and one rejected feature. You should be able to unfold evaluation step by step and demonstrate with tests that implementation and design agree.

## Common Pitfalls

- Treating the course as a second syntax class, memorizing rules without explaining behavior.
- Copying interpreter code without being able to trace environments and closures.
- Testing only successful paths rather than error locations and type boundaries.
- Assuming one paradigm is universally superior while ignoring problems, users, and implementation cost.
- Adding many features without stable semantic rules and regression tests.

## AI-Era Perspective

AI can generate interpreter skeletons, tests, and draft language rules, but semantic consistency still requires human checks of derivation, scope, and type boundaries. Real evidence of learning is explaining why a program behaves as it does and identifying where generated code violates the rules. This ability to move from specification to behavioral verification transfers to static analysis, language servers, and code transformation tools.

## Related Pages

- [Lower Series: Compiler Principles](part-2-compiler-principles.md)
- [PKU MiniC Compiler Practice](PKU-Minic-Compiler-Practice.md)
- [Computational Theory](../computational-theory/computational-theory.md)
