# Harness Engineering

A project-based course on making coding agents reliable in real repositories through five subsystems: instructions, state, verification, scope, and session lifecycle.

## Descriptions

- Offered by: The walkinglabs open source community course [Learn Harness Engineering](https://walkinglabs.github.io/learn-harness-engineering/en/), not a for-credit university course
- Prerequisites: A real code repository, familiarity with Git and the command line, and some experience using a coding agent
- Programming Languages: Language-agnostic. The projects use the same Electron app and involve repository configuration, scripts, and verification commands
- Difficulty: 🌟🌟
- Format: 14 text-based conceptual lessons and 8 progressive hands-on projects, not a video lecture series
- Estimated Workload: This guide estimates 6-10 hours of reading and 20-30 hours for the projects; the official course does not publish a single total workload

## Course Positioning

A model that can generate code is not necessarily a model that can complete engineering work reliably in a repository. Common failures include skipped steps, broken tests, changes that exceed the requested feature, and declarations of success without evidence. The course treats these as one problem: how to give an agent a readable, traceable, verifiable working environment.

The central idea is not to collect longer prompts. It is to make the repository the agent's system of record. Instructions explain how to work, state records progress, verification supplies evidence, scope limits each task, and the session lifecycle defines how work starts and ends. These five subsystems form the course's current Harness taxonomy.

The course alternates text lessons with projects. Each project's output becomes the starting point for the next one. It is most useful to developers already using coding agents on real projects who want to reduce rework and build reusable workflows. Commands and permission models vary by tool, so the templates still need to be adapted to each repository.

## Learning Outcomes

After completing the course, you should be able to:

- Explain why model capability and a single prompt do not guarantee reliable engineering work.
- Create agent-readable instructions, persistent state, and a feature list for a repository.
- Turn "done" into a condition supported by tests, static checks, or an end-to-end run.
- Limit a session to one explicit feature while preserving recoverable progress.
- Design initialization, execution, verification, cleanup, and handoff steps.
- Decide when a single loop should become a multi-node workflow instead of adding automation blindly.

## The Five Subsystems

| Subsystem | Question it answers | Inspectable artifact |
| --- | --- | --- |
| Instructions | What should the agent read, and in what order should it work? | Repository entry guide, layered documentation, task instructions |
| State | What is done, what is in progress, and what comes next? | Progress log, feature list, session handoff |
| Verification | What evidence shows that the task is actually complete? | Tests, lint, type checks, smoke or end-to-end runs |
| Scope | What may this session change? | One feature goal, definition of done, explicit exclusions |
| Session Lifecycle | How does a session start, recover, finish, and clean up? | Initialization script, closing checklist, recoverable state |

These are not five independent files. They may live across `AGENTS.md`, project documentation, feature lists, progress records, and verification scripts. What matters is that each subsystem has a clear responsibility and the agent can find it when needed.

## Course Structure

The official syllabus contains 14 conceptual lessons and 8 projects. The material can be grouped into the following stages.

| Stage | Lessons | Focus |
| --- | --- | --- |
| Recognize the problem | L01-L02 | Why strong models still fail and the five subsystems |
| Repository as system of record | L03-L04 | A single source of truth and progressive disclosure |
| Preserve continuity | L05-L06 | Persistent progress and initialization as its own phase |
| Control scope | L07-L08 | One feature at a time and machine-readable boundaries |
| Finish with evidence | L09-L11 | Verification gaps, end-to-end testing, observability |
| Manage session boundaries | L12 | A clean, recoverable state at the end of every session |
| Move from manual to automatic | L13 | Goal loops, timer loops, and maker-checker separation |
| Move from loops to graphs | L14 | Nodes, edges, shared state, routing, and when a graph is worthwhile |

The eight projects build on the same Electron app. Early projects compare prompt-only work with a minimal Harness, then add an agent-readable workspace, multi-session continuity, scope control, self-verification, and a complete Harness. The final projects extend the method to automated loops and workflow graphs. A beginner does not need to automate everything at once.

## Learning Recommendations

1. Read L01-L02 first and use one of your own failure cases to identify which subsystems were missing.
2. Start with the official P01 comparison, keeping the task, model, and acceptance criteria fixed while changing only the Harness configuration.
3. Create a short repository entry guide and place detailed documentation where it can be read on demand instead of building one giant rules file.
4. Check the environment at the start of each session and record completed work, remaining work, verification results, and the next step at the end.
5. Treat the feature list as a scope boundary. Select one feature and do not hide unfinished work by rewriting the list.
6. Establish a minimal verification loop before adding automation. Add orchestration only when evidence shows that manual intervention is the bottleneck.

## A Practical Session Lifecycle

Use the following sequence to structure an agent session.

1. **Initialize**: Confirm the branch, dependencies, test commands, and current workspace state are usable.
2. **Select scope**: Choose one feature and write its definition of done.
3. **Read context**: Let the agent read the entry guide and relevant documents instead of relying on chat history.
4. **Execute and verify**: After making changes, run tests, static checks, or the end-to-end flow.
5. **Fix and rerun**: Preserve failure evidence, repair the problem, and rerun the same verification.
6. **Clean up and hand off**: Record changes, evidence, remaining questions, and the next session's starting point.

The goal is not an agent that never fails. It is a process where failures are visible, progress is recoverable, and completion can be demonstrated.

## Practical Deliverable

Build a reproducible Harness in a real repository with:

- An agent-readable repository entry guide.
- A machine-readable or clearly structured feature list.
- A progress and handoff record that survives across sessions.
- A set of runnable verification commands and their expected results.
- A comparison of the same task under a baseline and an improved configuration.

The comparison should state the task, model, acceptance criteria, changed scope, verification evidence, and failure types. Do not rely only on subjective impressions or irreproducible chat screenshots.

## Common Pitfalls

- Equating a Harness with one long prompt while ignoring state, scope, verification, and session boundaries.
- Adding many rules and automations at once without measuring whether they reduce rework.
- Letting the agent declare success without runnable evidence.
- Advancing several features in one session until context, state, and changes become difficult to control.
- Copying official templates into every project without checking commands, directory layout, and acceptance criteria.

## AI Perspective

As code generation becomes cheaper, engineering bottlenecks shift toward context organization, permission boundaries, result verification, and cross-session collaboration. Harness Engineering does not remove the developer's judgment. It translates existing engineering constraints into processes an agent can read, execute, and verify. Developers who can inspect real repository work are less likely to be misled by output that merely looks complete.

## Course Resources

- [Chinese course website](https://walkinglabs.github.io/learn-harness-engineering/zh/)
- [English course website](https://walkinglabs.github.io/learn-harness-engineering/en/)
- [Official GitHub repository](https://github.com/walkinglabs/learn-harness-engineering)
- [Templates and checklists](https://walkinglabs.github.io/learn-harness-engineering/en/resources/)

## Further Reading

- [Anthropic: Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents), one of the references listed by the official course, provides more background on Harness design for long tasks.
