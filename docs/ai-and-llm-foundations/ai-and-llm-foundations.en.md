# AI and LLM Fundamentals

A learning guide that moves from intuition about language models to verifiable engineering practice. The focus is not memorizing terminology, but building a knowledge framework for judging capability boundaries.

## Core Questions

- What happens between training and an answer from a large language model, and which stages can introduce errors?
- What do tokens, the context window, sampling, and prompts each affect?
- How do you distinguish “sounds plausible” from “supported by evidence”?
- What inputs, outputs, costs, and failure handling does a minimal LLM application need?

## Prerequisites

You can begin if you can use Python to read and write files, call functions, and process JSON. To understand the training material, you should also cover vectors and matrix multiplication in linear algebra, conditional probability, and the basics of backpropagation in neural networks. If you have never programmed before, complete the programming fundamentals exercises before moving into the engineering sections.

## Learning Objectives and Boundaries

After completing this guide, you should be able to explain the differences between pretraining, instruction fine-tuning, human feedback, and inference-time computation, understand the main parameters of a model call, and design repeatable observations for simple answers.

This guide covers foundational concepts and minimal experiments. It does not cover training large models, fine-tuning algorithms, or distributed training systems in depth. It also cannot replace a rigorous mathematics course; when evaluating conclusions, return to the papers and evaluation data to check their conditions of applicability.

## Concept Map

| Layer | Key Concepts | Questions You Should Be Able to Answer |
| --- | --- | --- |
| Representation | Text, tokens, embeddings | What input and internal representations does the model see? |
| Training | Pretraining, fine-tuning, alignment | Where do parameters come from, and why does behavior change? |
| Inference | Context, sampling, decoding | Why can the same input produce different outputs? |
| Application | Prompts, tools, retrieval | How do you turn an answer into a controllable feature? |
| Verification | Baselines, failure cases, cost | How do you prove that a change actually helps? |

## A Recommended Route

1. Start by distinguishing training from inference, and diagram how data enters the model and how the model generates tokens.
2. Study tokenization and the context window, observing how text length, input structure, and output length relate.
3. Make repeated calls with fixed inputs and record how performance changes with settings such as sampling temperature.
4. Read the request and response structures of a minimal chat application before introducing a framework.
5. Build a first model-only version of a “course materials Q&A assistant” and save ten test questions.
6. Then move into the RAG, agent, and evaluation chapters, adding evidence and verification mechanisms layer by layer.

The example used throughout this guide is the “Course Knowledge Assistant”: it answers questions based on course materials supplied by the user and cites its sources. In the first stage, it may use only the model's own knowledge, deliberately exposing guesses made without materials. Later chapters add retrieval, tools, and evaluation.

## Fixed Evaluation Set v1

This guide consistently uses `KZ-eval-v1`, with the materials version recorded as `KZ-corpus-v1`. There are 20 questions in total: E01–E10 are direct single-passage evidence questions, E11–E15 require synthesizing evidence from multiple passages, and E16–E20 have no answer in the materials, with refusal as the expected behavior. The initial ten-question smoke set, `KZ-smoke-v1`, contains only E01–E10. It is a subset of the fixed set and cannot replace the full evaluation.

The subsequent fundamentals, HF, RAG, agent, evaluation, and deployment pages use the same numbering, splits, and materials version. Each case record contains `case_id`, `split`, `corpus_version`, `expected_evidence_ids`, and `expected_behavior`; each run also records `config_version` and `parent_run_id` so results can be traced back to the previous stage.

## Minimal Experiment

Use E01–E10 from `KZ-smoke-v1` for the initial smoke experiment. Five questions can be answered directly from the course materials, while five lack necessary information in a model-only setting. Fix the model version and sampling settings, run each question three times, and record the answer, whether the model refused, whether citations exist, latency, and usage. The goal is not to select the best-looking run, but to establish a starting point for classifying failures; subsequent regression checks must use the full `KZ-eval-v1`.

Experiment records should include inputs, model identifiers, parameters, outputs, timing, and notes. Do not record real keys, personal information, or protected materials without permission.

## Common Pitfalls

- Treating the context window as reliable memory and ignoring omissions in long contexts.
- Assuming that lower sampling randomness means greater factual accuracy.
- Claiming that the model “understands” based on one demo question, without a fixed question set and repeated experiments.
- Confusing knowledge from model training, context supplied by the user, and data returned by external tools.
- Comparing only final text, without comparing cost, latency, refusal, and error severity.

## Practical Deliverable

Submit a “Minimal LLM Call Experiment Report” containing a flowchart, a ten-question test table, three categories of failure cases, and one improvement hypothesis. The report must identify the model and settings so others can reproduce the experiment under the same conditions, rather than merely attaching chat screenshots.

## Course Resources

- [Hugging Face LLM Course: Chinese entry point](https://huggingface.co/learn/llm-course/zh-CN/chapter1/1)
- [Hugging Face LLM Course: English entry point](https://huggingface.co/learn/llm-course/chapter1/1)
- [This guide's Prompt Engineering course](../prompt-engineering/Prompt-Engineering.md)
- [Next step: LLM Application Development](../llm-application-development/llm-application-development.md)

## Further Resources

- [Prompt Engineering Guide](https://www.promptingguide.ai/zh): consult it for specific techniques; it does not replace foundational experiments.

## AI-Era Perspective

The foundational skill in the AI era is not competing with models in memory, but understanding their probabilistic generation mechanisms and turning uncertainty into observable, testable engineering problems. The more fluently a model can generate answers, the more you need to practice constructing counterexamples, checking sources, and stating limitations.
