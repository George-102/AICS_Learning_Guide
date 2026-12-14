# AI-Assisted Software Engineering

A practical guide to incorporating AI coding assistants into testing, review, continuous integration, and migration workflows.

## Core Questions

- Once a feature runs, why should you believe it is correct, safe, and maintainable?
- How do you review large AI-generated changes rather than passively accepting them line by line?
- How can tests and CI/CD become the acceptance boundary for AI work?
- During a system upgrade or framework migration, how do you control risk and preserve a rollback path?

## Prerequisites

You should be able to complete a small project independently and be familiar with Git branches, automated tests, and code review. Before starting this chapter, complete [LLM Application Development](../llm-application-development/llm-application-development.md) and [RAG and Knowledge Engineering](../rag-and-knowledge-engineering/rag-and-knowledge-engineering.md), using their Course Knowledge Assistant as your practice object and retaining a failure record from a model service timeout or outage. Understanding dependency management, logging, and basic deployment workflows will help. If you are new to coding assistants, first cover [feature implementation fundamentals](../ai-assisted-software-development/GitHub-Copilot-App.md); do not skip program debugging.

## Positioning and Boundaries

AI-assisted software development concerns implementation: turning requirements into code and locating problems at runtime. AI-assisted software engineering concerns trustworthy delivery: designing test strategies, reviewing risk, establishing continuous integration, controlling migrations, and measuring quality. Both can happen in the same repository, but “the page opens” cannot substitute for engineering quality.

This guide does not promise that AI can automatically guarantee safety. Changes involving authentication, payments, permissions, personal data, and infrastructure all require clear ownership, domain review, and a rollback plan. Tests produced by an assistant may also verify only the paths it imagined.

## Engineering Activity Map

| Activity | Core Question | AI Can Assist With | Humans Must Oversee |
| --- | --- | --- | --- |
| Test design | Which behaviors must be verified? | Generate boundary cases and explain coverage gaps | Acceptance criteria and risk prioritization |
| Code review | Is the change safe and maintainable? | Locate risks and summarize diffs | Architectural trade-offs and final approval |
| CI/CD | Can every change be verified repeatedly? | Write pipelines and repair scripts | Permissions, secrets, and release policy |
| Migration | How can the old approach be replaced safely? | Inventory call sites and perform mechanical transformations | Compatibility, gradual rollout, and rollback |
| Quality measurement | Did improvement actually occur? | Aggregate logs and propose hypotheses | Metric definitions and effectiveness judgments |

## An Executable Route

1. Add tests describing key behaviors to existing code and establish a green baseline first.
2. Ask the assistant for a test checklist for the new feature, then manually remove invalid cases and add boundary conditions.
3. Limit the scope of generated changes and require explanations of design trade-offs and affected modules.
4. Run tests, static checks, and type checks locally, saving the actual output.
5. Put the same commands in CI to ensure the work does not pass only on your machine.
6. Review the diff, paying particular attention to error handling, permissions, input validation, and dependency changes.
7. Design gradual rollout and rollback for high-risk changes; do not treat a merge as a successful release.

## Test Strategy

Do not merely count tests. Tests should cover normal paths, boundary inputs, exception paths, and regression risks, and should make clear which dependencies were replaced and which external services were not called. AI is well suited to adding table-driven cases, but expected values must come from requirements and established conventions, not directly from accidental behavior in the current implementation.

For the Course Knowledge Assistant, verify at least empty questions, overly long questions, duplicate materials, missing sources, and searches with no results. When retrieval or the model service is unavailable, return an explainable failure rather than fabricating an answer. Keep only a small number of critical end-to-end flows, avoiding unstable external services in every commit.

## Review Checklist

- Does the change address one clear problem, without unrelated formatting or refactoring?
- Are new inputs validated, and are error messages safe and actionable?
- Are new dependencies necessary, and have their versions and licenses been checked?
- Will the tests actually fail when needed, or do they assert only implementation details?
- Do logs avoid exposing prompts, keys, document contents, and personal data?
- Is failure evidence preserved, and do retries have boundaries and cost limits?
- Have run instructions, configuration examples, and rollback steps been updated?

## Migration Practice

Before migration, establish a behavioral baseline for the old path, inventory call sites and configuration, and choose a small pilot. Automated transformation suits mechanical replacements, not decisions about compatibility strategy. Old and new paths should be able to run in parallel for comparison, with a switch back to the old version if metrics behave abnormally. Before deleting old code, confirm there are no hidden callers or data dependencies.

## Common Pitfalls

- Having the assistant write both implementation and tests, then treating the same assumptions as independent verification.
- Looking only at test pass rates without checking critical exception paths and real runtime results.
- Placing real keys in CI or giving release tasks overly broad permissions.
- Migrating all modules at once without gradual rollout, backups, or rollback evidence.
- Delegating code review to a model and abandoning human responsibility.

## Practical Deliverable

Establish a reproducible engineering workflow for the Course Knowledge Assistant: a test matrix, review checklist, CI configuration, a record of repairing one failed pipeline, and verification and rollback instructions for a small dependency upgrade. Acceptance evidence should include commands, results, change scope, and residual risks.

## Course Resources

- [GitHub Copilot CLI for Beginners](GitHub-Copilot-CLI.md)
- [Google Engineering Practices](https://google.github.io/eng-practices/)
- [This guide's Modern Software Engineering](../software-engineering/modern-software-engineering.md)

## Further Resources

- [Harness Engineering](../ai-assisted-software-development/harness-engineering.md): turn scope, state, and verification into repository constraints that agents can read.

## AI-Era Perspective

The faster code is generated, the faster unverified changes can accumulate. The core of AI-assisted software engineering is not having the assistant perform more steps, but encoding the team's quality standards as executable checks, so every generation has clear acceptance criteria, every failure has evidence, and every release has a way back.
