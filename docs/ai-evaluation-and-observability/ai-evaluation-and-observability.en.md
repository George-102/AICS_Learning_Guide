# AI Evaluation and Observability

A guide to building fixed evaluation sets, runtime observability, and failure attribution methods.

## Core Questions

- How do you move from “this answer looks good” to repeatable effectiveness judgments?
- How should correctness, citations, refusal, latency, and cost be measured together?
- After changing the model, prompt, retrieval, or tools, how do you know whether the change helped?
- How are production failures detected, located, and reviewed?

## Prerequisites

You should know Python, JSON, logging, and basic statistical analysis, and be able to run automated tests. Complete a minimal LLM application and retain its inputs and outputs. If you lack data organization experience, first practice writing failure cases as structured records.

## Positioning and Boundaries

Evaluation answers “how well does the system perform on which tasks?” Observability answers “what actually happened during this run?” Offline evaluation uses fixed samples and repeated experiments; online observability examines real traffic, anomaly trends, and specific failure traces. They complement each other: one successful production interaction cannot replace systematic evaluation, and a static benchmark cannot prove production stability.

This guide provides a methodological framework, not a promise that one score represents all quality. Small-sample results are useful for finding problems and detecting clear regressions, but not for inferring all user scenarios. Automated scoring, LLM judges, and human judgment each have biases, so the evaluators themselves must be spot-checked.

## Running Example: Course Knowledge Assistant

The Course Knowledge Assistant reuses `KZ-eval-v1` and `KZ-corpus-v1` from the [fixed evaluation set v1](../ai-and-llm-foundations/ai-and-llm-foundations.md): E01–E10 are direct single-passage evidence questions, E11–E15 require synthesizing evidence from multiple passages, and E16–E20 have no answer in the materials. The initial `KZ-smoke-v1` is only the E01–E10 subset and cannot replace the full evaluation. After fixing the model version, prompt, and retrieval configuration, run all 20 questions and record answers, citations, refusals, latency, and usage. Rerun the same set after every change, retaining `case_id`, `split`, `expected_evidence_ids`, `expected_behavior`, `config_version`, and `parent_run_id`.

## Metric Layers

| Layer | Example Metrics | Explanation |
| --- | --- | --- |
| Retrieval | Whether evidence was recalled, ranking | Distinguish “not found” from “cannot answer” |
| Generation | Factual correctness, complete conditions | Do not judge only fluent language |
| Citations | Sources exist and support conclusions | Correct IDs do not imply correct content |
| Refusal | Correct refusal when no answer exists | Excessive refusal also reduces usefulness |
| Performance | Latency, usage, cost per run | Report alongside quality |
| Stability | Timeouts, parsing failures, variation across runs | Expose systemic problems |

When reporting averages, also provide sample size, distributions, and severe errors. Ten cases can support a learning experiment, but state the limitations and avoid dressing up small numbers as universal conclusions.

## Evaluation Set Construction

1. Collect questions from real tasks and failure cases rather than using only polished demos.
2. Specify expected behavior, acceptable evidence, and information that must not appear.
3. Cover normal, boundary, unanswerable, adversarial, and cross-material synthesis scenarios.
4. Separate the development set from the holdout set; do not use the holdout set for repeated tuning.
5. Fix run configurations and save raw outputs, citations, and scoring rationales.
6. Add new failure cases periodically while retaining old cases for regression checks.

When personal or protected materials are involved, anonymize them first and confirm permission to use them. Evaluation data must not flow into external services without review.

## Observability Design

Use a correlation identifier for every request to connect API, retrieval, model, and tool calls. Record model and prompt versions, retrieval configuration, candidate evidence, timing, errors, and scoring results, but avoid saving complete sensitive content by default. Set access controls, retention periods, and redaction rules for logs.

In production, monitor error rate, refusal rate, latency percentiles, cost trends, and user feedback. When metrics behave abnormally, locate recent changes first, then break results down by version, task type, and failure category. Alerts should be actionable, rather than merely announcing “the model got worse” without evidence.

## Scoring and Attribution

Combine rule checks, human review, and model-assisted review. Rules deterministically check fields, citation ID existence, formatting, and permissions. Semantic support requires humans or calibrated reviewer models to compare conclusions with evidence case by case, recording methods, versions, rationales, and uncertainty. Model scoring helps scale evaluation but still requires spot-checking to avoid being misled by length, style, or citation formatting.

For attribution, save the failure trace first: what the question was, what was retrieved, what the model received, what it returned, and what the user saw. Change one major variable at a time to determine where a fix came from.

## Common Pitfalls

- Reporting results on questions repeatedly seen during training or tuning.
- Reporting only overall average scores, concealing severe errors and excessive refusal.
- Letting a model score itself without spot-checking the scoring basis and consistency.
- Recording complete prompts and sensitive materials while neglecting privacy and access control.
- Testing only one question after changing the model, prompt, and retrieval, making it impossible to distinguish the source of gains.

## Practical Deliverable

Create a baseline report for the Course Knowledge Assistant using all 20 `KZ-eval-v1` questions, including failure classification, sampled scoring calibration, an observability dashboard plan, and one improvement experiment. Do not claim complete effectiveness using only the E01–E10 smoke subset. Report quality and cost together, and state sample limitations and unresolved problems.

## Course Resources

- [Microsoft Learn: Operationalize generative AI applications](https://learn.microsoft.com/zh-cn/training/paths/operationalize-gen-ai-apps/)
- [Agent Engineering](../agent-engineering/agent-engineering.md)
- [Next step: AI Application Deployment Engineering](../ai-application-deployment-engineering/ai-application-deployment-engineering.md)

## Further Resources

- [RAG and Knowledge Engineering](../rag-and-knowledge-engineering/rag-and-knowledge-engineering.md): check retrieval and generation failures separately.

## AI-Era Perspective

As models iterate faster, evaluation is needed to distinguish real progress from random variation. As systems grow more complex, observability is needed to explain an individual user's failure. Evaluation and observability are not post-launch extras; they are the evidence base that enables continuous improvement of AI products.
