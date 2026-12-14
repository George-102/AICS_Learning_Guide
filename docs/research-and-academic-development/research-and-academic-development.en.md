# Research and Academic Development

Start with a testable question, then practice reading papers, reproducing experiments, keeping records, and writing, while choosing research opportunities carefully.

## Core Questions

- How does a worthwhile research question differ from an engineering task?
- How can you judge a paper's claims, evidence, and scope?
- What should you record during reproduction, and how can you distinguish implementation errors from problems in the original work?
- How can you contact an advisor or team and assess whether an opportunity fits you?

## Audience and Prerequisites

This guide is for learners with foundational programming, probability and statistics, and linear algebra who can read English technical material. Start with a small reading and reproduction project of 20–30 hours before pursuing a longer research commitment. Opportunities vary by institution, team, and region; no university-specific program is presented here as universally available.

## From Question to Testable Claim

A research question need not be grand, but it must specify an object, conditions, and an observable result. Draft it with this template:

> In [object or system], when [condition] changes, does [metric] change in [direction or amount]? My hypothesis is [claim], which I will test through [experiment or analysis] while controlling [key variables].

If the only answer you can formulate is “is this method good?”, you still need comparison targets, data, metrics, and failure conditions.

## Paper Reading Process

Use [How to Read a Paper](https://web.stanford.edu/class/ee384m/Handouts/HowtoReadPaper.pdf) as a methodological reference, but rely on your own notes to decide whether to continue.

1. **Locate:** Read the title, abstract, and conclusion, then write down the research question, method, and main claim.
2. **Evidence:** Check whether the experimental setup, data, baselines, metrics, and ablations support the claim.
3. **Details:** Trace key equations, implementation details, and limitations, recording assumptions you cannot confirm.
4. **Transfer:** Identify where the conclusion applies and where it does not.
5. **Output:** Summarize the problem, method, evidence, limitations, and one follow-up question on half a page.

Reading notes should not be excerpts alone. For every paper, write at least one sentence beginning “I disagree with, or remain uncertain about,” and explain what evidence would resolve it.

## Literature Note Template

| Field | Content |
| --- | --- |
| Basic information | Title, authors, year, link |
| Research question | What the paper tries to solve |
| Core method | Inputs, outputs, and key mechanisms |
| Evidence | Data, baselines, metrics, ablations |
| Scope of conclusion | Conditions on which the conclusion depends |
| Reproduction details | Code, data, parameters, hardware |
| My question | One question that can be investigated further |

## Reproduction Experiment Record

The goal of reproduction is not identical numbers but understanding how results arise. Run the smallest example first, then gradually approach the original setup.

- [ ] Record code versions, dependencies, data sources, and run commands.
- [ ] Specify hardware, random seeds, training duration, and cost constraints.
- [ ] Preserve raw outputs, not only the best filtered results.
- [ ] Separate code errors, data differences, evaluation differences, and uncertainties in the original work.
- [ ] Run key metrics at least three times, or explain why repetition was impossible.
- [ ] Record discrepancies and try to construct a minimal counterexample.
- [ ] Summarize which conclusions are supported and which remain undecided.

## Experiment Log Template

```text
Date and question:
Current hypothesis:
Variables changed in this run:
Data, code, and environment versions:
Results and location of raw logs:
Differences from expectations or the original work:
Possible explanations:
Smallest next validation step:
```

Change only a few variables per run, otherwise differences become hard to attribute. For human data, restricted data, or experiment safety, confirm permissions, ethics, and team rules first.

## Contacting an Advisor or Team

Do your homework before reaching out. Read their recent work, identify a specific question, and show that you can complete a relevant small task. Do not mass-send identical letters or simply say you are “interested in AI.”

> Hello, I read your [paper or project] and have a question about [specific issue]. I previously completed [relevant exercise or reproduction] and recorded [evidence]. I would like to understand [question] further and can commit [hours] per week. If you have a suitable public reading task or advice for beginners, I would be grateful.

Before making contact, confirm course or project rules, time commitments, and contribution expectations. If there is no reply, remain polite and continue building independent projects or attending public learning activities.

## Evaluating a Research Opportunity

- Is there a clear problem, task, and deliverable?
- How does the advisor or team provide feedback, and how often do you communicate?
- Which prerequisites must you learn, and is the learning curve reasonable?
- How will your work be credited in authorship, acknowledgments, or outputs?
- What are the licensing and publication boundaries for data, code, and papers?
- Is the time commitment compatible with coursework, health, and personal life?

Specific summer programs, institutional opportunities, and paid research experiences are not universally available. Before applying, verify the organizer, costs, eligibility, data use, and exit terms. Admission to a particular program is not the only evidence of research ability.

## Deliverable

Complete a small reproduction package. Choose a paper with public code or a clearly described method, and submit a half-page reading report, environment and run records, at least one repeatable result, an explanation of differences from the original work, and one follow-up experiment idea. You do not need to beat the reported metrics. Others should be able to understand what you did, why the result is credible, and which uncertainties remain.

## Common Pitfalls

- Chasing trending topics without reading problem definitions, baselines, and limitations.
- Attributing reproduction failures to “mystery” instead of recording environments and differences.
- Running only the author's best reported result without preserving raw logs.
- Pursuing publication too early while neglecting fundamentals and verifiable contributions.
- Describing a university program as a path available to everyone.
- Ignoring data licenses, academic integrity, and contribution credit.

## Related Pages

- [AI-Assisted Learning](../ai-assisted-learning/ai-assisted-learning.md)
- [Lifelong Learning and Career Growth](../lifelong-learning-and-career-growth/lifelong-learning-and-career-growth.md)
- [Technical Communication and Teamwork](../technical-communication-and-teamwork/technical-communication-and-teamwork.md)

## AI-Era Perspective

AI can help with search, explain equations, draft experiments, and inspect code, but it can also fabricate citations, hide failed results, or bypass essential reasoning. Research training therefore needs raw records, repeatable runs, and active attempts to disprove conclusions. A researcher's value lies in asking good questions, designing fair comparisons, recognizing the boundaries of evidence, and taking responsibility for conclusions.
