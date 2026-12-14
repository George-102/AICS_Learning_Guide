# Berkeley CS169: Building Maintainable Software with Tests, Design, and Collaboration

A CS169 software-engineering course that places requirements, design, testing, refactoring, and teamwork inside one continuously evolving software project.

## Course Overview

- **Source:** UC Berkeley, CS169 Software Engineering
- **Prerequisites:** A complete project experience in at least one language, plus familiarity with Git, HTTP, and basic web development
- **Programming language:** Determined by the project requirements of the selected term
- **Language of instruction:** English course materials
- **Difficulty:** Intermediate to advanced
- **Estimated effort:** 90–140 hours according to this guide, including projects and collaboration exercises
- **Format:** Project iterations, code review, testing, and design discussions

## Course Positioning

CS169 focuses on turning personal programming ability into the engineering ability to sustain maintainable software. Organized around the software lifecycle, it covers requirements analysis, architecture design, test-driven development, refactoring, behavior-driven development, and teamwork, emphasizing small commits, rapid feedback, and continuous integration.

It is neither a framework tutorial nor a list of design patterns. Learners must make trade-offs under real constraints: when a feature is complete, whether an interface is stable, whether a test is effective, and how a changed requirement reaches the code. Many project questions have no unique answer, but the reasons must be justified through tests, design, and user scenarios.

The materials are primarily English and involve substantial collaboration processes. Independent learners can use peer review, simulated code reviews, and a fixed iteration cadence to gain team experience, but finishing the readings is not the same as completing engineering training. Classroom processes cannot fully reproduce production, which also requires operations, security, and more complex organizational coordination.

## Learning Objectives

After completing the course, you should be able to:

- Turn vague requirements into user stories and acceptable scenarios
- Use test-driven development to guide small, complete code changes
- Distinguish unit, integration, and end-to-end tests and design an effective test hierarchy
- Recognize duplication, coupling, and unstable interfaces and refactor incrementally
- Use Git branches, code review, and continuous integration to maintain a team rhythm
- Record the reasons for design decisions and adjust them based on feedback
- Make explicit trade-offs among functionality, quality, time, and maintainability

## Core Modules

| Module | Central question | Inspectable artifact |
| --- | --- | --- |
| Requirements and scenarios | Whose problem are we solving? | User stories and acceptance criteria |
| Test-driven development | How can small tests guide design? | Red-green-refactor record |
| Design and refactoring | Which changes should remain local? | Before-and-after refactoring comparison |
| Behavior-driven development | How can shared language verify behavior? | Scenario tests |
| Collaboration and CI | How can changes safely reach the main branch? | Reviews and pipelines |
| Project iteration | How should scope change in response to feedback? | Release notes and retrospectives |

## Learning Recommendations

1. **Define the project boundary first.** Specify target users, core scenarios, non-goals, and acceptance criteria to avoid scope creep.
2. **Deliver only a few complete features per iteration.** Starting from a user scenario, complete the code, tests, documentation, and demonstration.
3. **Practice small red-green-refactor cycles.** Write a failing test, add the minimal implementation, and clean up the design only after the test passes.
4. **Focus code review on concrete evidence.** Identify correctness, readability, test gaps, and interface risks rather than giving generic praise or criticism.
5. **Make CI failures visible.** Tests, static checks, and builds should have explicit commands and clear ownership for fixes.
6. **Keep a retrospective every iteration.** Record estimation errors, causes of rework, and next-cycle adjustments instead of reporting only completed features.

## Deliverable

Build a small software project through continuous iteration and submit at least two reviewable engineering records. The project may be a web application, internal tool, or service with a real user scenario, but it must have a clear functional boundary and runnable tests.

Include requirements and acceptance scenarios, an architecture or data-model description, test strategy, CI configuration, at least one code-review record, and final release notes. Select one requirement change and show how tests, design, and implementation adapted together. Independent learners should also preserve commit history and per-iteration verification results rather than submitting only an unexplained code archive.

## Common Pitfalls

- Equating software engineering with learning more frameworks while ignoring requirements, tests, and collaboration
- Testing only ideal paths or testing implementation details instead of behavior
- Refactoring a large amount of code at once, making functional regressions impossible to assess
- Treating code review as formatting checks without discussing design and risk
- Skipping iterations and retrospectives in independent study and pursuing a single final push

## AI-Era Perspective

As generated code becomes cheaper, software engineering will place greater emphasis on problem definition, test quality, interface design, and change management. AI can suggest implementations and tests, but developers must still judge coverage, refactoring safety, and whether requirements are expressed correctly. CS169 provides a way to bring generative capability into a verifiable engineering process.

## Official Resources

- [Berkeley CS169 course homepage](https://cs169.org/)
- [Google Engineering Practices](https://google.github.io/eng-practices/): An optional supplement on code review and engineering practice

## Next Steps

- [Database Systems](../database-systems/database-systems.md)
- [Harness Engineering](../ai-assisted-software-development/harness-engineering.md)
- Continue into project experience and portfolio work to organize demonstrable engineering evidence
