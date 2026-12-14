# GitHub Copilot App

An introductory course for practicing AI pair programming, providing context, and reviewing code through small application projects.

## Course Overview

- Source: GitHub's official learner repository, [Copilot App for Beginners](https://github.com/github/copilot-app-for-beginners)
- Prerequisites: proficiency in one programming language, familiarity with basic Git operations, and the ability to read errors and run tests
- Programming language: follow the repository's actual examples; the approach transfers to a familiar technology stack
- Difficulty: 🌟🌟
- Estimated time: this guide estimates about 20–35 hours to complete the exercises
- Access conditions: the course repository is publicly readable; using the Copilot product may require an account, subscription, or organizational authorization. Check GitHub's current documentation for eligibility and pricing

## Course Positioning

This course places AI-assisted development in the context of concrete application requirements, letting learners practice describing tasks, supplying relevant files, inspecting generated code, and improving implementations incrementally. It is suitable as a first project route for working with coding assistants, not as proof that “AI can complete an entire project automatically.”

This page focuses on feature implementation: understanding requirements, modifying code, running programs, and diagnosing ordinary errors. Test strategy, code review workflows, CI/CD, and system migration belong to [Software Engineering Skills](../ai-assisted-software-engineering/ai-assisted-software-engineering.md) and require separate quality evidence. The tools may overlap, but the two concerns must not be conflated.

## Learning Objectives

After completing the course, you should be able to:

- Break a large requirement into small tasks that can be accepted independently.
- Give a coding assistant the necessary files, constraints, and success criteria.
- Review generated code for data flow, boundary conditions, and error handling.
- Use a minimal run or test to determine whether the implementation meets the requirement.
- Preserve one failed attempt and explain how you improved the context or task breakdown.

## Content Map

| Stage | Exercise Focus | Acceptance Evidence |
| --- | --- | --- |
| Requirement breakdown | User stories, inputs and outputs, scope | A small-task list and definition of done |
| Context provision | Relevant files, interfaces, project conventions | The assistant can locate the correct module |
| Code generation | Incremental changes, naming, error handling | The minimal feature runs |
| Debugging collaboration | Reproduce the problem, propose hypotheses, verify fixes | A failing test becomes passing |
| Retrospective improvement | Compare different prompts and context | Change records and lessons learned |

## Learning Recommendations

1. Draw the application's core data flow manually before asking the assistant to implement a small feature.
2. Allow each task to modify only explicitly listed files or modules, avoiding unrelated refactoring.
3. Interface examples and existing code style are more effective than a long, vague request.
4. After generation, inspect input validation, null values, exception paths, and resource cleanup line by line.
5. When an error occurs, save a minimal reproduction first, then ask the assistant for possible causes and test one hypothesis at a time.
6. After completing each feature, write the acceptance steps yourself and run them independently; the assistant's claim of completion is not evidence.

## Running Example: Course Knowledge Assistant

The guide's shared example is a course materials Q&A assistant: the user submits a question, and the system finds evidence in the course materials and generates an answer with sources. During development, first implement “storing and retrieving questions and answers” and “keyword search over a fixed materials list,” without calling a real model yet.

Get create, read, update, and delete operations working with in-memory data, then add a command-line Q&A entry point. Keep data structures and function boundaries clear, leaving room to replace components later for RAG retrieval, agent tool calls, evaluation, and serving. Do not introduce a vector database, framework, and cloud service all at once.

## Prompt and Context Template

When assigning a task to the assistant, state at least four things:

- Goal: what user-visible behavior should be added or fixed?
- Constraints: which files may be changed, and which interfaces must not be broken?
- Evidence: where are the relevant code, tests, errors, and expected outputs?
- Acceptance: what command or operation should be run, and what result counts as complete?

This is not a fixed incantation. The more ambiguous the task, the more you should clarify it first; the more specific the task, the more attention you should pay to inspecting output and verifying results.

## Common Pitfalls

- Asking the assistant to rewrite the entire application at once, making it impossible to locate which instruction or code caused the problem.
- Treating unexecuted code as complete while ignoring dependencies, paths, and platform differences.
- Pasting only the last line of an error without the triggering conditions, input, and minimal reproduction.
- Deleting tests or changing requirements just to make the code pass.
- Stuffing all context into the model, burying the key files and constraints.

## Practical Deliverable

Submit a runnable minimal Course Knowledge Assistant containing a requirement breakdown, incremental commits, ten fixed test inputs, run instructions, and a record of one failed fix. The code should start in a clean environment by following the instructions, and you should be able to explain every core module without AI assistance.

## Course Resources

- [GitHub Copilot App for Beginners](https://github.com/github/copilot-app-for-beginners)
- [This guide's Harness Engineering](harness-engineering.md)
- [Next step: AI-Assisted Software Engineering](../ai-assisted-software-engineering/ai-assisted-software-engineering.md)

## Further Resources

- [Google Engineering Practices](https://google.github.io/eng-practices/): extend code review and testing awareness to real repositories.

## AI-Era Perspective

As the cost of generating code falls, developer value shifts increasingly toward problem definition, context selection, and judgment of results. Knowing how to use AI is not the same as being able to deliver software. Stable efficiency comes only from bringing generated artifacts into a running, debugging, and review process, rather than accumulating hidden code that is difficult to maintain.
