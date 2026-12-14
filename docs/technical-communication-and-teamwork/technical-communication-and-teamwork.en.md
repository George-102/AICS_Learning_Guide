# Technical Communication and Teamwork

Write technical decisions as reviewable records, turn feedback into concrete actions, and help teams collaborate through clear interfaces and evidence.

## Core Questions

- How can you help readers quickly understand the problem, approach, trade-offs, and next step?
- How can code review check correctness, maintainability, and knowledge transfer at the same time?
- How can meetings and asynchronous collaboration reduce lost information?
- How should you update the relevant people during disagreements, blockers, or incidents?

## Audience and Prerequisites

This guide is for learners who can finish small projects independently, commit code with Git, and are preparing for course teams or group projects. Set aside 12–20 hours to complete a real document and a mock review. Communication technique cannot substitute for content: everything must rest on verifiable facts and code.

## Identify the Reader and Task First

Before writing, answer: who is reading, what do they need to do, what do they already know, and when is a decision due? The same content may need different versions, but do not copy and paste until the context disappears.

| Document type | Reader | Questions it should answer |
| --- | --- | --- |
| README | New user or reviewer | What is it, why does it exist, and how do I run it? |
| Design document | Collaborator or reviewer | What are the problem, approach, trade-offs, and risks? |
| Runbook | User or maintainer | What are the prerequisites, steps, expected results, and failure handling? |
| Retrospective | Project members | What happened, why, and how should we improve? |
| Status update | Relevant stakeholders | What is the current state, blocker, next step, and decision owner? |

## Design Document Template

```markdown
# Title and Status
Author, date, and status: draft / in review / decided / superseded

## Problem
Users, context, constraints, and success criteria.

## Goals and Non-Goals
What this solves and what it explicitly does not solve.

## Approach
Main components, data flow, interfaces, and key workflows.

## Alternatives
At least one alternative and why it was rejected.

## Risks and Validation
Unknowns, test methods, and rollback or fallback paths.

## Open Questions
Who needs to decide what, and by when?
```

Document status matters. Update or mark decisions as superseded when they change; do not make readers guess among versions.

## Writing Checklist

- [ ] State the conclusion or purpose at the beginning.
- [ ] Define terms when they first appear.
- [ ] Number steps in order and include prerequisites and expected results.
- [ ] Replace abstract adjectives with concrete examples.
- [ ] Distinguish facts, assumptions, recommendations, and open questions.
- [ ] Link to stable sources and explain what each link contains.
- [ ] Remove background irrelevant to the reader's task.
- [ ] Follow the document once from a clean environment and record sticking points.

Use the [Google technical writing course](https://developers.google.com/tech-writing/overview) to practice structure, tone, and readability, but adapt to your team's actual readers.

## Code Review Process

Review should improve quality and transfer knowledge, not display personal style. Authors should self-review first, and reviewers should understand the requirement first.

### Author

- [ ] Explain the problem, approach, and verification results.
- [ ] Keep each change focused and avoid unrelated refactoring.
- [ ] Provide tests, screenshots, or reproduction steps.
- [ ] Flag the parts you are uncertain about.
- [ ] Confirm your understanding of each comment before changing code or explaining your decision.

### Reviewer

- [ ] Check correctness, security, and requirements before style.
- [ ] Classify comments as blocking, suggested, or questioning.
- [ ] Point to the code location and possible impact instead of saying “bad.”
- [ ] Explain the rationale and offer an actionable alternative direction.
- [ ] Distinguish personal preference from team conventions.
- [ ] Give a clear conclusion when an issue is resolved.

Review comment template: “At [location], I am concerned about [specific risk]. Under [condition], [outcome] could occur. Consider [change or validation]. If [assumption] holds, the current approach may be fine.”

When no peer is available, record a five-minute design walkthrough or turn the design document into an asynchronous review request. During self-review, check whether you lead with the conclusion, distinguish facts from assumptions, and give each comment a location and rationale. Then ask a peer to annotate the same checklist asynchronously. You can also practice incident updates and meeting notes in writing, checking whether a reader can answer “What is the current state, what happens next, and who needs to act?” from the record alone.

## Meetings and Asynchronous Collaboration

Send an agenda, goal, and decisions needed before a meeting. Afterward, record decisions, owners, deadlines, and open questions. If no decision is possible, specify what evidence is needed next instead of continuing the discussion.

```text
Topic:
Goal:
Decision:
Rationale:
Actions: owner / deadline / acceptance method
Open questions:
Next check-in:
```

An asynchronous update should let readers quickly answer: where are we, what happens next, and do I need to act? Do not write only “still in progress.”

## Feedback and Conflict

Use an “observation, impact, request” structure instead of judging personality.

> I noticed [specific behavior or result], which affected [reader or process] by [impact]. Could you [specific request] by [time]? If you have different information, we can check it together.

When technical disagreements arise, confirm shared goals and constraints, then list verifiable alternatives. Use a small experiment, benchmark, or user test to decide rather than seniority or volume.

## Incident Communication Template

```text
Current impact:
Start time and how it was detected:
Confirmed facts:
Unconfirmed hypotheses:
Temporary mitigation:
Owner:
Next update time:
```

Keep a fixed update cadence during an incident. Even without a new conclusion, explain what is being verified. The retrospective should focus on system improvements rather than treating an individual's mistake as the entire root cause.

## Deliverable

Add a design document to an existing project and complete a peer review. Include the problem, approach, alternatives, risks, and open questions, plus at least five specific review comments and a record of how you handled them. A peer should be able to run or evaluate the project from the document, explain the rationale for every change, and know which decisions still need validation.

## Common Pitfalls

- Documenting only the final approach without the problem, alternatives, and trade-offs.
- Writing vague or personally judgmental review comments.
- Holding many meetings without decisions, owners, or deadlines.
- Putting all background in the README so readers cannot find key steps.
- Replacing explicit status and next steps with “synced.”

## Related Pages

- [Modern Software Engineering](../software-engineering/modern-software-engineering.md)
- [Project Experience and Portfolio](../project-experience-and-portfolio/project-experience-and-portfolio.md)
- [Internships and Job Search Preparation](../internships-and-job-search-preparation/internships-and-job-search-preparation.md)

## AI-Era Perspective

AI can draft documents, summarize meetings, and propose review comments, but it can omit context, overstate certainty, or generate plausible details that do not exist. Provide original requirements, verify facts, assign responsibility, and preserve decision sources. Team collaboration is shifting from producing more text to making critical information traceable, open to challenge, and actionable.
