# RAG and Knowledge Engineering

A hands-on RAG guide covering materials cleaning, chunking, retrieval, evidence citation, and evaluation.

## Core Questions

- Why does giving a model more materials not necessarily produce more accurate answers?
- What problems do text chunking, metadata, keyword search, and vector retrieval each solve?
- How do you determine whether an error comes from retrieval, context organization, or generation?
- How do you turn “answer based on the materials” into a verifiable, maintainable system?

## Prerequisites

You should know Python, JSON, file handling, and basic API calls, and understand LLM context and structured output. First complete the model-only baseline in [LLM Application Development](../llm-application-development/llm-application-development.md) before starting this chapter.

## Positioning and Boundaries

RAG extends the information available to a model by retrieving external evidence. It suits questions that require sources, change frequently, or involve private materials. Knowledge engineering addresses source provenance, licensing, quality, versioning, and access permissions, determining which evidence a system can safely use.

RAG is not a guarantee of facts. Retrieval may fail to find evidence, find the wrong passage, or miss a key qualification; the model may also misinterpret correct evidence. Both retrieval and generation must therefore be evaluated, rather than judging only whether the final answer sounds fluent. Whether materials may be processed and whether users are authorized to access them should be checked before retrieval, not filtered after generation.

## Running Example: Course Knowledge Assistant

The Course Knowledge Assistant uses the `KZ-corpus-v1` materials and the [fixed evaluation set v1](../ai-and-llm-foundations/ai-and-llm-foundations.md): E01–E10 are direct single-passage evidence questions, E11–E15 require synthesizing evidence from multiple passages, and E16–E20 have no answer. The initial smoke run uses only E01–E10; the full evaluation must cover all 20 questions. The RAG stage adds evidence IDs, section titles, and access markers, requiring answers to cite the IDs actually retrieved. When the materials contain no answer, the system should explicitly state that evidence is insufficient rather than filling the gap with model knowledge and presenting it as a conclusion from the materials.

## Processing Pipeline

| Stage | Key Tasks | Common Failures |
| --- | --- | --- |
| Acquisition | Sources, licenses, versions | Using outdated or unauthorized materials |
| Parsing | Headings, paragraphs, tables | Misaligned tables or headers mixed into body text |
| Chunking | Semantic completeness, moderate overlap | Separating conditions from exceptions |
| Indexing | Metadata, keywords, vectors | Lost units or duplicate chunks |
| Retrieval | Query understanding, candidate ranking | Finding only similar wording |
| Context organization | Deduplication, limits, source preservation | Key evidence truncated |
| Generation and citation | Evidence-based answers, refusal | Citations that do not match conclusions |
| Evaluation | Retrieval hits, answer correctness | Measuring only global averages |

## Retrieval Design

Establish an explainable keyword baseline before introducing vector or hybrid retrieval. For short queries, first clarify the course, section, and terminology. When there are too many results, improve filtering and ranking rather than stuffing every candidate passage into the context.

There is no universally optimal chunk size; experiment according to content structure. Preserve metadata such as heading paths, source IDs, and page numbers so answers can be traced back to the original. Use structure-aware handling for tables, code, and lists, and test them separately.

## Evidence and Citations

Ask the model to answer only from the supplied evidence and cite specific IDs. Programs can deterministically check whether cited IDs exist, are correctly formatted, and belong to materials the user may access, but these checks cannot prove that the evidence semantically supports the conclusion.

Semantic support assessment should be performed by calibrated human reviewers or calibrated reviewer models, comparing conclusions with evidence case by case and recording the review method, reviewer or model version, rationale, and uncertainty. Preserve and recheck disagreements rather than treating format pass rate as evidence support rate. If the model uses knowledge outside the materials, the system should require disclosure or refusal rather than mistaking correctly formatted citations for correct content.

Users may access only materials they are entitled to view. In multi-user settings, permission filtering must happen at retrieval time, and metadata and caches must also be isolated to prevent disclosure through citations, logs, or side channels.

## Learning Recommendations

1. Confirm the 20 `KZ-eval-v1` questions, expected evidence, and materials version before choosing a chunking and retrieval approach; the E01–E10 smoke set is only a subset.
2. Record retrieved documents, rankings, and final answers separately to avoid attributing every error to the model.
3. Label failure types for each question, such as “answer exists but was not retrieved,” “wrong evidence,” or “answer misread the evidence.”
4. Fix the model and parameters for controlled experiments, changing only one of chunking, retrieval, or context strategy at a time.
5. Include questions with no answer in the materials and check whether the system refuses.
6. Retain a manual spot-check set covering qualifications, negations, numbers, and multi-passage synthesis.

## Common Pitfalls

- Assuming vector retrieval is always better than keyword search, ignoring exact terminology matches.
- Believing smaller chunks are always better, breaking semantic relationships among conditions, examples, and conclusions.
- Pasting materials directly into prompts without deduplication, permission checks, or length control.
- Evaluating only answers without checking retrieval recall and evidence ranking.
- Declaring correctness merely because a citation ID exists, without verifying that the citation supports the conclusion.

## Practical Deliverable

Submit the RAG version of the Course Knowledge Assistant: materials documentation, evaluation records for all 20 `KZ-eval-v1` questions, retrieval and citation records, at least five failure cases, and a controlled comparison of one strategy improvement. Reuse the case identifiers, splits, and lineage fields, and report retrieval hit rate, correct-answer rate, appropriate-refusal rate, and cost separately. Record citation-format checks separately from semantic support assessments, and explain that the sample is very small and cannot be generalized to all questions.

## Course Resources

- [DeepLearning.AI: Building and Evaluating Advanced RAG](https://www.deeplearning.ai/courses/building-evaluating-advanced-rag): check the current course page for access, assignments, and certificate policies.
- [LLM Application Development](../llm-application-development/llm-application-development.md)
- [Next step: Agent Engineering](../agent-engineering/agent-engineering.md)

## Further Resources

- [Hugging Face LLM Course Chinese entry point](https://huggingface.co/learn/llm-course/zh-CN/chapter1/1): strengthen your understanding of how models interpret materials and generate answers.

## AI-Era Perspective

RAG connects model capabilities with organizational knowledge, but the real advantage is not connecting a vector database. It lies in trustworthy knowledge, controllable updates, clear permissions, and measurable effectiveness. The engineering focus in the AI era is shifting from “can answer” to “the basis for the answer is traceable.”
