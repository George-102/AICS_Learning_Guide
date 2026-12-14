# Generative AI for Beginners

Microsoft's introductory generative AI course, connecting prompting, retrieval, and application development concepts through examples with multiple models and tools.

## Course Overview

- Source: Microsoft's official GitHub repository, [Generative AI for Beginners](https://github.com/microsoft/generative-ai-for-beginners)
- Prerequisites: the ability to read Python examples and understand APIs, JSON, and basic software development; mathematics is not a hard prerequisite for beginners
- Programming language: mostly Python examples, with multiple services and tools also covered
- Difficulty: 🌟🌟
- Estimated time: this guide estimates about 30–50 hours for selected reading, plus 15–25 hours for projects
- Access conditions: the course repository is publicly readable; model services, cloud resources, and quotas used in examples may require accounts or incur charges. Check each provider's current documentation

## Course Positioning

The course covers prompt engineering, retrieval augmentation, image and audio generation, agents, and responsible AI. Its strengths are broad scope and concrete examples, making it suitable for quickly building a map of generative AI applications before choosing an area to explore in depth.

The course is neither a complete manual for a single model provider nor a production system design textbook. Tools and models change frequently, and repository examples may require adjustments to interfaces, permissions, and dependencies. Distinguish course concepts, example implementations, and current service terms; do not treat demo code as a safe production solution.

## Learning Objectives

After completing the course, you should be able to:

- Describe the main task types in generative AI and their applicability boundaries.
- Compare the effects of zero-shot, few-shot, and structured prompts.
- Explain why retrieval augmentation can reduce unsupported answers and what it cannot solve.
- Organize a model call into a small application with inputs, outputs, and failure handling.
- Identify basic risks involving privacy, bias, content safety, and resource costs.

## Content Map

| Topic | Suggested Focus | Self-Check Question |
| --- | --- | --- |
| Prompts and model capabilities | Instructions, examples, limitations | How do you prove a prompt change helped? |
| Retrieval augmentation | Evidence selection and context | What happens without relevant materials? |
| Multimodal generation | Inputs, outputs, quality evaluation | How do you judge usefulness rather than novelty? |
| Tools and agents | Decisions, calls, boundaries | Which data and operations can the model access? |
| Responsible AI | Privacy, safety, misuse | Who discovers failures, and what is the fallback? |

## Learning Recommendations

1. Read the repository's course overview and prerequisite notes first, selecting chapters as needed instead of mechanically completing every example.
2. Run the minimal example for each chapter first, then change one variable at a time and observe inputs, outputs, and failures.
3. Check quotas, regions, and permissions before using cloud service examples; if you do not want to incur charges, prioritize local or simulated-data exercises.
4. Keep example keys in environment variables or a secrets management system, and never commit them to the repository.
5. Record the model identifier, dependency versions, and run date for each example to avoid treating old results as current conclusions.
6. After completing a topic, redo the experiment with your own questions rather than copying only the course data.

## Practical Deliverable

Reuse the guide's shared course materials Q&A assistant and the [fixed evaluation set v1](../ai-and-llm-foundations/ai-and-llm-foundations.md). Prepare the `KZ-corpus-v1` materials and all 20 `KZ-eval-v1` questions. First reproduce model-only answers on the E01–E10 smoke subset, then implement keyword retrieval and pass relevant passages to the model as context. The full comparison must cover all 20 questions.

Require the model to identify material IDs in its answers and refuse when evidence is insufficient. Save two categories of results: questions the materials can answer and questions they do not cover. Compare whether retrieval reduces fabrication, while recording incorrect citations, omissions, and latency rather than showing only the best cases.

## From Examples to an Independent Project

Copying an example proves only that the environment works, not that you understand the design. After reproduction, make at least one active change: swap the materials, add an unanswerable question, adjust the output structure, or simulate a service failure. Predict the result, then run a verification. If the result differs from your prediction, record the difference first, then return to the course concepts and official documentation for an explanation.

Chapters may be selected by interest, but prompts, retrieval, and agents build on one another. Complete one closed-loop text Q&A workflow before moving to multimodal systems or complex tools, avoiding the acquisition of too many new products without a comparable baseline.

## Common Pitfalls

- Signing up for multiple paid services simultaneously without first understanding what problem the example solves.
- Treating model names, prices, and availability in the course as long-term facts.
- Running only successful examples without handling authentication failures, timeouts, and exhausted quotas.
- Copying prompts containing real materials into external services while ignoring privacy and licensing.
- Treating RAG as a guarantee of facts while ignoring retrieval errors and evidence interpretation errors.

## Course Resources

- [Official Generative AI for Beginners repository](https://github.com/microsoft/generative-ai-for-beginners)
- [LLM Application Development guide](llm-application-development.md)
- [RAG and Knowledge Engineering](../rag-and-knowledge-engineering/rag-and-knowledge-engineering.md)

## Further Resources

- [Hugging Face LLM Course Chinese entry point](https://huggingface.co/learn/llm-course/zh-CN/chapter1/1): strengthen your understanding of model and training mechanisms.

## AI-Era Perspective

The entry barrier for generative AI is falling, but turning a demo into a trustworthy application still requires judging evidence, managing permissions, and controlling failures. A broad course is useful for building a map; deeper engineering work depends on fixed datasets, reproducible experiments, and explicit quality standards.
