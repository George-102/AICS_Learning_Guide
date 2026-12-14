# Hugging Face LLM Course

A public course that starts with Transformers, tokenizers, and language modeling, then progresses to fine-tuning and deployment practice.

## Course Overview

- Source: Hugging Face's official learning platform, course title LLM Course
- Prerequisites: Python, basic linear algebra, and probability; the later sections require an understanding of neural network training
- Programming language: Python
- Difficulty: 🌟🌟🌟
- Estimated time: this guide estimates about 40 hours for selected core chapters and 60–90 hours including experiments
- Language: a [Chinese entry point](https://huggingface.co/learn/llm-course/zh-CN/chapter1/1) is available, but translation coverage and updates may lag behind the English version

## Course Positioning

The course breaks large language models into modules that can be verified step by step: first, understand how Transformers represent sequences; then study tokenizers, causal language modeling, pretraining data, and training objectives; finally, encounter fine-tuning and inference deployment. Its strength is the close relationship between concepts and coding exercises, making it suitable for learners who want to genuinely open the model's “black box.”

This is not a course limited to chat techniques. If your goal is to build applications quickly, start with prompt design and application interfaces. If you want to judge model behavior, diagnose fine-tuning failures, or understand inference costs, this route is a better fit. Some chapters depend on ecosystem tools, and interfaces, model availability, and hardware requirements change; use current documentation and project configuration as the authority.

## Learning Objectives

After completing the course, you should be able to:

- Explain the roles of self-attention, positional representations, and causal masking in language modeling.
- Inspect tokenization results and explain why token counts do not equal character counts.
- Describe the relationship between a language model's training objective and the text generation process.
- Use a small model for inference, data preparation, and basic fine-tuning experiments.
- Record experiment versions, data, and evaluation results rather than showing only one successful output.

## Content Map

| Stage | Content | Suggested Deliverable |
| --- | --- | --- |
| Sequence representation | Transformers, tokenizers, attention | A flowchart from input to hidden representation |
| Language modeling | Pretraining, datasets, training objectives | A description of a small next-token prediction experiment |
| Generation mechanisms | Decoding strategies, sampling parameters | A comparison table of multiple generations with fixed inputs |
| Model adaptation | Fine-tuning, evaluation, tool ecosystem | A data card and experiment record |
| Inference deployment | Quantization, serving fundamentals | Latency and resource records for local inference |

## Learning Recommendations

1. Read the Chinese version first to build intuition. When terminology or code differs, compare the English original page and confirm whether both discuss the same version.
2. For each chapter, work through a small example by hand before running the code, avoiding the mistake of treating library defaults as model principles.
3. Prepare Chinese, English, code, and mixed-symbol texts for the tokenizer, comparing lengths and segmentation results.
4. Use small models you can afford and data with clear public licenses; you do not need to start by training a large model.
5. Before fine-tuning, save baseline outputs from the unmodified model and fix the evaluation questions, avoiding judgments based only on feel.
6. Include environment dependencies, model identifiers, data scale, and failure cases in experiment records so results can be reviewed.

## Practical Deliverable

Reuse `KZ-eval-v1` and `KZ-corpus-v1` from the [fixed evaluation set v1](ai-and-llm-foundations.md) rather than creating new questions. First complete zero-shot answers on the E01–E10 smoke subset, then refine instructions and answer formatting. Reserve E11–E20 for comparing performance before and after fine-tuning, avoiding repeated tuning that treats the holdout set as training data. If resources allow, perform a small fine-tuning experiment using some of this material.

The final submission should include not only model files, but also data documentation, split methodology, an evaluation table, at least five failure cases, and resource consumption records. Evaluation records retain `case_id`, `split`, `corpus_version`, `expected_evidence_ids`, and `expected_behavior`, supplemented by `config_version` and `parent_run_id`. Do not treat outputs on the training set as proof of generalization.

## Reading and Experiment Sequence

If time is limited, prioritize tokenizers, language modeling objectives, and generation mechanisms before reading about fine-tuning. Do not start with the most complex training configuration. After each experiment, write three sentences: what changed, what you observed, and what remains unexplained. The third sentence is often the most valuable question for the next chapter.

Before downloading models, check file size, license, and local resources. When an example cannot run, record the specific blocker and continue with a smaller substitute model or simulated input; do not misclassify an environment problem as a conceptual error.

## Common Pitfalls

- Merely running notebooks without changing inputs or inspecting intermediate results, which does not teach model mechanisms.
- Treating translated Chinese pages and English pages as word-for-word equivalents while ignoring chapter updates and version differences.
- Assuming that more fine-tuning data is always better, neglecting data quality, licensing, privacy, and duplicate samples.
- Claiming improved model capability based on a few hand-picked examples.
- Blindly pursuing larger models while ignoring GPU memory, latency, cost, and actual task requirements.

## Course Resources

- [Hugging Face LLM Course Chinese entry point](https://huggingface.co/learn/llm-course/zh-CN/chapter1/1)
- [Hugging Face LLM Course English entry point](https://huggingface.co/learn/llm-course/chapter1/1)
- [This guide's AI and LLM Fundamentals overview](ai-and-llm-foundations.md)

## Further Resources

- [Hugging Face Agents Course](https://huggingface.co/learn/agents-course/zh-CN/unit0/introduction): move on to tool calling and agent experiments after completing the fundamentals.

## AI-Era Perspective

Understanding training and inference mechanisms helps developers make informed choices between changing prompts, switching models, adding retrieval, and fine-tuning. Model calls are becoming easier to make; what is truly scarce is the ability to construct clean data, design controlled experiments, and recognize illusory improvements.
