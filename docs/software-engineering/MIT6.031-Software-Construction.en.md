# MIT 6.031: Software Construction

Use TypeScript to learn how specifications, testing, abstract data, and clear interfaces produce software that is safe, understandable, and ready for change.

## Course Overview

- **University:** MIT
- **Full course title:** 6.031 *Software Construction*
- **Material status:** The official public entry page currently presents the Spring 2022 course archive; it should not be described as an active term
- **Official prerequisites:** The course entry page does not list formal prerequisites
- **Recommended preparation for this guide:** Proficiency in one programming language, plus basic data structures, recursion, debugging, and Git
- **Programming language:** TypeScript
- **Difficulty:** 🌟🌟🌟🌟
- **Estimated effort:** 100–140 hours according to this guide, including reading, problem sets, and project debugging
- **Format:** Course notes, five problem sets, the Star Battle group project, and two quizzes

## Course Positioning

The core of 6.031 is not learning more syntax but moving from “the code runs” to “the code can be justified, understood, and maintained.” The course organizes its material around three goals: safe from bugs, easy to understand, and ready for change. Learners must consider both current correctness and future change, moving from function specifications and testing to abstract data types, concurrency, and engineering ethics.

The course suits learners who can already write small programs but want to improve code structure, testing strategy, and design expression. It does not cover the full software lifecycle and does not replace training in requirements, deployment, or operations; [Berkeley CS169](Berkeley-CS169.md) and [Modern Software Engineering](modern-software-engineering.md) complement those areas.

## Course Scope

| Topic | Key question | Observable outcome |
| --- | --- | --- |
| Static checking and TypeScript | How can types expose errors early? | A small module with type constraints |
| Testing and code review | How can behavior be justified and regressions detected? | Unit tests and review records |
| Specifications and contracts | What may callers rely on? | Preconditions, postconditions, and exception notes |
| Mutability and debugging | How does state change, and how are errors located? | Immutable design and debugging notes |
| Abstract data types | How is representation separated from use? | ADTs, representation invariants, and abstraction functions |
| Interfaces, generics, and recursion | How can reuse and hierarchy be expressed? | Generic interfaces and recursive data processing |
| Grammars and parsing | How can text become structure? | A small parser |
| Concurrency and communication | How are shared state and asynchronous behavior managed? | Promise, mutual-exclusion, or message-passing experiments |
| Version control and ethics | How do collaborators work and take responsibility? | Team workflow and ethics case analysis |

## Learning Objectives

After completing this route, you should be able to:

- Specify function inputs, outputs, side effects, and exceptional behavior.
- Use static types and tests to reduce defects instead of relying only on execution.
- Design abstract data types and explain representation invariants and abstraction functions.
- Make justified trade-offs among mutability, performance, and understandability.
- Use interfaces, generics, and recursion to organize reusable code.
- Identify shared state, races, and communication boundaries in concurrent programs.
- Give specific, actionable, evidence-based code-review comments.

## Official Resources

- [Official MIT 6.031 entry page](https://web.mit.edu/6.031/): Currently presents the Spring 2022 archive and links the notes, assignments, and project materials
- [Spring 2022 course archive](https://web.mit.edu/6.031/www/sp22/): Reading list, five problem sets, Star Battle project, quizzes, and calendar
- [Spring 2022 reading list](https://web.mit.edu/6.031/www/sp22/#readings): Course notes organized by topic and the main self-study sequence
- [Star Battle project](https://web.mit.edu/6.031/www/sp22/projects/starb/): Official group-project entry for practicing design, implementation, and collaboration
- [Historical OCW course page](https://ocw.mit.edu/courses/electrical-engineering-and-computer-science/6-005-software-construction-spring-2016/): Historical material only; it does not represent the current TypeScript route

## Learning Route

1. **Establish a quality coordinate system first.** Read the course introduction and analyze a small program you have written using safety, understandability, and readiness for change.
2. **Build TypeScript and testing foundations.** Complete the static-checking, basic-type, and testing chapters before rewriting code.
3. **Move from specifications to ADTs.** Write function specifications, implement one data structure as an ADT, and explain its representation invariant and abstraction function.
4. **Handle change and reuse.** Study mutability, interfaces, generics, and recursion, recording how each design change affects callers.
5. **Complete a small integrated project.** Following the spirit of Star Battle, implement a testable module and retain its design notes and review record.
6. **Enter concurrency and ethics.** Complete an experiment with promises, mutual exclusion, or message passing, then analyze the technical choice's impact on users.

## Deliverable

Choose a narrowly scoped TypeScript module, such as a task queue, text analyzer, or small parser. Include source code, type definitions, function specifications, an ADT explanation, automated tests, one known limitation, and a design-decision record.

During acceptance, a reviewer should be able to run the tests from a clean environment, explain the representation invariant, and identify one concurrency or exception-handling boundary. This is an integrated exercise designed by the guide for independent learners, not an official course assignment.

## Common Pitfalls

- Treating the course as TypeScript syntax and aiming only for successful compilation.
- Testing only normal inputs and ignoring boundaries, exceptions, and state changes.
- Copying implementation details into specifications instead of documenting caller-visible contracts.
- Treating ADTs as a list of class names without being able to explain representation invariants.
- Retaining global mutable state for performance without recording the reason or concurrency risk.
- Adopting AI-generated code without being able to explain the design or verify the result.

## Perspective in the AI Era

Generative tools can quickly produce types, tests, and refactoring suggestions, but they can also mistake local execution for overall correctness. The value of 6.031 is its vocabulary for review: specifications state intended behavior, tests preserve evidence, ADTs isolate change, and code review exposes assumptions. Learners should use AI for drafts and feedback while independently verifying contracts, test coverage, and the final design.

## Further Reading

- [Google Engineering Practices](https://google.github.io/eng-practices/): Supplementary reading on code review and engineering practice
- [Community learning notes and assignment repository](https://github.com/pengzhangzhi/self-taught-CS/tree/main/Software Construction): Unofficial; use only as an example of learning records

## Next Steps

- [Modern Software Engineering](modern-software-engineering.md)
- [Berkeley CS169](Berkeley-CS169.md)
- [AI-Assisted Software Engineering](../ai-assisted-software-engineering/ai-assisted-software-engineering.md)
