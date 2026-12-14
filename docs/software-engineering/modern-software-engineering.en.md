# Modern Software Engineering: From Working Code to Maintainable, Verifiable, Evolvable Software

A path that establishes code-quality foundations with MIT 6.031, then develops requirements, testing, refactoring, and teamwork through Berkeley CS169.

## Core Questions

Modern software engineering asks not only whether a program can be written, but whether software can be understood, modified, verified, and delivered over time. Central questions include how requirements become testable behavior, how design limits the impact of change, how teams integrate safely, and how engineering decisions can be reviewed against evidence.

## Prerequisites

- At least one personal project containing multiple modules
- Proficiency with Git, the command line, debuggers, and automated testing
- Basic data structures, algorithm complexity, and the web or client runtime model
- Ability to read English technical documentation and communicate about code

## Learning Sequence

| Order | Resource | Focus | Suggested effort |
| --- | --- | --- | --- |
| 1 | [MIT 6.031 Software Construction](MIT6.031-Software-Construction.md) | Correctness, clarity, and modifiability | 60–90 hours |
| 2 | [Berkeley CS169](Berkeley-CS169.md) | Requirements, test-driven development, refactoring, and collaboration | 90–140 hours |
| 3 | Real project iterations | Validating engineering skills through releases and maintenance | Ongoing |

MIT 6.031 emphasizes single-module design and code quality; CS169 emphasizes the full software lifecycle and team process. They complement each other, but you need not finish every 6.031 topic before starting CS169. Once you understand function specifications, abstractions, and testing basics, you can proceed in parallel.

For independent study, ask a peer to act as reviewer or use an old project for a second iteration. Preserve genuine feedback and evidence of changes rather than presenting a one-off rewrite as incremental evolution.

At the end of each iteration, classify unresolved issues as unclear requirements, design constraints, or estimation errors. The next iteration can then adjust scope or process deliberately.

When evaluating the final project, consider not only feature count but also whether a new developer can quickly understand the code, run the tests, and make changes safely.

## Path One: MIT 6.031

6.031's central goals are safety, clarity, and ease of change. It covers function specifications, abstract data types, exceptions, testing, concurrency, and design patterns, making it useful for correcting the habit of accepting anything that runs. The point is not to memorize principles but to apply them to interfaces, comments, and tests.

## Path Two: CS169

CS169 places engineering principles inside a continuously iterated project. Requirement stories, scenario tests, code review, and continuous integration establish the delivery rhythm. It is better suited to collaboration and change management, but learners need enough coding ability first; otherwise all their time goes into implementing features.

## Deliverable

Complete two full iterations of a small project. In the first, implement the core scenarios and establish tests. In the second, add features or revise the design in response to genuine feedback while preserving regression tests and release notes.

Include requirements and non-goals, a module diagram, test strategy, code-review records, continuous-integration results, and an explanation of one refactoring. Review records should identify concrete problems and evidence of resolution, not merely say reviewed. Finally, build and run the project in a clean environment and state known limitations.

## Common Pitfalls

- Equating engineering skill with the number of frameworks and tools you know
- Having only feature tests and no boundary, exception, or regression tests
- Writing a design document once and letting it drift from the code and actual decisions
- Equating teamwork with alignment meetings while lacking traceable review and verification
- Claiming that a product meets requirements without real users or feedback

## AI-Era Perspective

AI can participate in coding, test generation, and documentation maintenance, but it does not automatically take responsibility for requirement decisions, quality, or change risk. Modern software engineering turns those responsibilities into executable processes: explicit acceptance criteria, verifiable evidence, bounded changes, and retrospectives that improve the next iteration. Developers must gradually move from being only code authors to system designers and quality reviewers.

## Official Resources

- [Berkeley CS169 course homepage](https://cs169.org/)
- [Google Engineering Practices](https://google.github.io/eng-practices/): An optional supplement on code review and engineering practice
