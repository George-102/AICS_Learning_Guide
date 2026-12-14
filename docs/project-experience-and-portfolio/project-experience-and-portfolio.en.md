# Project Experience and Portfolio

Turn coursework, exercises, and ideas into runnable, understandable, verifiable project evidence rather than a collection of screenshots.

## Core Questions

- How can a project demonstrate that you can analyze a problem, make trade-offs, and deliver a result?
- How can an unfamiliar reviewer quickly run, understand, and evaluate your work?
- How should you balance project count, complexity, and completeness?
- What should be public, and what involves privacy, licensing, or academic integrity?

## Audience and Prerequisites

This guide is for learners who have completed foundational programming, can manage code with Git, and can finish a small program independently. Set aside 20–40 hours for your first portfolio-ready project, then add one verifiable piece of evidence per iteration. Projects may come from coursework, exercises, or personal work, but you must follow the applicable rules.

## A Portfolio Is Not a Repository List

Reviewers usually give you very little time. One clear small project is more persuasive than several unfinished ones. Your portfolio should let a reviewer do three things: understand the problem, reproduce the result, and judge your contribution. The README, demo, tests, and decision records are part of the outcome, not decorative extras.

You may showcase a course project, but first confirm course policy, teammates' permission, and third-party resource licenses. Do not publish keys, private data, unauthorized datasets, or generated code you cannot explain.

## Project Selection Scorecard

Score each dimension from 1 to 5. Prefer a topic with a high total score that can reach a complete loop within two weeks.

| Dimension | Evaluation question |
| --- | --- |
| Problem clarity | Can you explain the user, context, and pain point in two sentences? |
| Manageable scope | Can you deliver one usable core workflow first? |
| Technical challenge | Does it contain design or engineering trade-offs you can explain? |
| Verifiability | Are there tests, benchmarks, evaluations, or user feedback? |
| Personal contribution | Which parts did you complete independently and can explain? |
| Presentation value | Can an unfamiliar reviewer understand the result in five minutes? |

## Project Completion Criteria

A project belongs in your portfolio only after it meets these criteria.

- [ ] The problem, target user, and non-goals are documented.
- [ ] A reviewer can install and run it from a clean environment by following the README.
- [ ] At least one core user path can be demonstrated end to end.
- [ ] Tests or evaluations show that success is not accidental.
- [ ] Known limitations, rejected approaches, and future plans are recorded.
- [ ] Code, commit history, and documentation support the description of your contribution.
- [ ] No keys, private data, or unauthorized materials are included.
- [ ] The license and third-party dependencies are explained.

## README Template

```markdown
# Project Name
One sentence explaining what problem you solve and for whom.

## Demo
Screenshot or GIF, with the key workflow explained.

## Problem and Goal
User context, core problem, and success metric.

## Approach and Trade-offs
Why this approach, and two alternatives you rejected.

## Running Locally
Requirements, installation steps, and a minimal example.

## Verification
Test commands, evaluation data, or a summary of user feedback.

## My Contribution
What you completed independently, collaboratively, or reused.

## Known Limitations
Unsupported cases, risks, and next steps.
```

If the demo needs an account or external service, provide test instructions and a fallback path. Do not make reviewers request permission before they can see the core result.

## From Exercise to Project

1. Choose a narrowly scoped topic from [Frontend Mentor challenges](https://www.frontendmentor.io/challenges) or from a small problem of your own.
2. Write minimal acceptance criteria before implementing the core workflow.
3. Add one engineering strength, such as testing, accessibility, performance measurement, or error handling.
4. Ask a peer to run the project from scratch using only the README, and record where they get stuck.
5. Fix one issue based on the feedback and retain before-and-after evidence.
6. Publish a one-page case explanation, not just the repository.

## Evidence Package Checklist

- Requirements summary: problem, user, goal, and non-goals.
- Decision records: at least two important trade-offs and their rationale.
- Verification results: tests, benchmarks, evaluation sets, or user feedback.
- Collaboration evidence: review comments, issue tracking, and release notes.
- Retrospective material: what went wrong, how you found it, and how you fixed it.
- Three-minute demo: problem, approach, result, limitations, and personal contribution.

## Reviewer Checklist

Ask a peer to answer these questions using only public materials. Anything they cannot answer becomes a target for the next revision.

- [ ] What problem does the project solve, and why is it worth solving?
- [ ] Can I run it without contacting the author?
- [ ] Which result demonstrates that the project works?
- [ ] What key trade-offs did the author make?
- [ ] What did the author personally contribute?
- [ ] What are the limitations, and are the next steps reasonable?

If you cannot find a peer for a live review, record a 3–5 minute walkthrough and one clean-environment run, self-assess with the checklist above, then send the recording, README, and two specific questions to a peer or study group for asynchronous review. State what you want checked, such as “Can you run it independently?” or “Which trade-off is unclear?” rather than asking only for “looks good.” For course projects or private data, confirm sharing permission first.

## Deliverable

Choose an existing project, write a one-page case explanation, and complete a clean-environment review. Include a problem summary, setup steps, core demo, personal contribution, verification results, two key trade-offs, and known limitations. The project passes review when a peer can run it without help from you and identify at least one design rationale and its supporting evidence.

## Common Pitfalls

- Using project count to hide incomplete work, leaving only screenshots and half-finished repositories.
- Showing only the final interface without explaining the problem, verification, or personal contribution.
- Listing frameworks without explaining why they are needed.
- Treating all generated code as independent ability when you cannot explain or debug it.
- Ignoring licensing, privacy, and course integrity rules.

## Related Pages

- [Modern Software Engineering](../software-engineering/modern-software-engineering.md)
- [Technical Communication and Teamwork](../technical-communication-and-teamwork/technical-communication-and-teamwork.md)
- [Internships and Job Search Preparation](../internships-and-job-search-preparation/internships-and-job-search-preparation.md)

## AI-Era Perspective

AI can accelerate prototyping, testing, and documentation, while also making work that merely looks complete cheaper to produce. A portfolio therefore needs reproducible runs, independent explanations, and verification evidence even more. Reviewers care less about how many prompts you wrote than whether you can judge whether generated output is correct and suitable, and whether you take responsibility for final quality.
