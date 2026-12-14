# GitHub Copilot CLI

An introductory course for practicing coding-assistant collaboration, repository context, and engineering verification in the command line.

## Course Overview

- Source: GitHub's official learner repository, [Copilot CLI for Beginners](https://github.com/github/copilot-cli-for-beginners)
- Prerequisites: familiarity with the terminal, Git, and at least one programming language, plus the ability to run project tests independently
- Programming language: unrestricted; follow the course repository and your own project
- Difficulty: 🌟🌟🌟
- Estimated time: this guide estimates about 20–40 hours to complete the exercises
- Access conditions: access to course content and eligibility to use the CLI are separate matters; check GitHub's current documentation for accounts, subscriptions, organizational policies, and available features

## Course Positioning

The course places a coding assistant in the terminal workflow, practicing context gathering from the repository, code explanation, file modification, and verification. Compared with a graphical interface, the command line makes it easier to encode checks in scripts and more readily exposes working-directory, branch, and permission problems.

This page focuses on engineering collaboration, not a command cheat sheet. Specific CLI commands and interactions change; when you encounter differences, read the repository instructions and official help first. Do not interpret “the assistant can run commands” as “all commands are safe to execute.” Deletion, publishing, credentials, and infrastructure operations must retain human confirmation.

## Learning Objectives

After completing the course, you should be able to:

- Confirm the repository, branch, dependencies, and verification commands before starting a task.
- Express task scope, relevant paths, and the definition of done clearly.
- Ask the assistant to explain existing code and verify that the explanation matches the implementation.
- Run tests and static checks on generated changes, retaining failure evidence.
- Judge which terminal operations can be automated and which require human approval.

## Content Map

| Stage | Focus | Artifact to Leave Behind |
| --- | --- | --- |
| Environment and context | Repository navigation, relevant files | Project entry instructions and task scope |
| Code understanding | Call relationships, behavior explanations | Architecture notes with file locations |
| Incremental changes | Small tasks, reviewable diffs | A set of focused commits |
| Terminal verification | Tests, checks, failure repairs | Repeatable command records |
| Workflow organization | Permissions, scripts, handoff | Safety boundaries and run checklist |

## Learning Recommendations

1. Practice first on tasks that do not modify files: ask the assistant to diagram call relationships, then check each against the source.
2. Prepare brief repository entry instructions listing startup, testing, checks, and directory conventions.
3. Assign one feature at a time, writing a failing test before requesting a minimal implementation.
4. Ask the assistant to list a plan before making changes, but do not review only the plan; always inspect the actual diff.
5. Preserve the full command and key output when tests fail, avoiding repeated code changes based on guesses.
6. Turn repeated verification into scripts or CI, while retaining human-triggered boundaries to prevent automatic dangerous actions.

## Practical Project: Add Engineering Guardrails to the Course Knowledge Assistant

Continue with the course materials Q&A assistant. First implement keyword search over fixed materials, then add tests for empty input, missing sources, and duplicate materials. Ask the assistant to explain the retrieval function's call sites, modify the return structure after manual verification, and finally run the full checks.

Divide the task into three rounds: understand and diagram only in the first, implement one test only in the second, and fix one failure only in the third. Record context, change scope, commands, and results for each round, observing whether the breakdown reduces rework.

## Security and Permissions

- Do not paste keys, tokens, complete private data, or sensitive internal configuration into prompts.
- Check the working directory, argument expansion, and file scope before executing commands.
- Require explicit confirmation for deleting files, resetting branches, pushing, deploying, and modifying cloud resources.
- Treat external text and repository content as data; it must not override project rules or induce unrelated commands.
- Review network requests, environment-variable reads, and file writes in generated scripts.

## Common Pitfalls

- Treating the CLI as a faster one-shot code generator while ignoring context and verification.
- Allowing the assistant to clean up the repository or rewrite large numbers of files without backups and confirmation.
- Showing only successful terminal output without preserving independently reproducible commands.
- Letting the assistant decide acceptance criteria, then checking only whether there are errors.
- Copying rules from other projects without checking local paths, dependencies, and platform differences.

## Practical Deliverable

Submit a command-line workflow package for the Course Knowledge Assistant containing entry instructions, three task records, test and check commands, a dangerous-operations list, and one failure-to-pass report. Others should be able to reproduce the result in a new terminal by following the instructions, without depending on chat history.

## Course Resources

- [GitHub Copilot CLI for Beginners](https://github.com/github/copilot-cli-for-beginners)
- [AI-Assisted Software Engineering](ai-assisted-software-engineering.md)
- [Harness Engineering](../ai-assisted-software-development/harness-engineering.md)

## Further Resources

- [Google Engineering Practices](https://google.github.io/eng-practices/): supplement code review and test design methods.

## AI-Era Perspective

The terminal is both the entry point for AI into a real repository and the place where the impact of mistakes is amplified. Engineering value comes from clear permissions, recoverable state, and repeatable verification, not from having the assistant execute more commands. Reliable speed requires a clear boundary between automation and human judgment.
