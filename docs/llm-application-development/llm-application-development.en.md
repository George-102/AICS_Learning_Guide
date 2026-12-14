# LLM Application Development

An application development guide covering model calls, structured output, retrieval, and runtime observability.

## Core Questions

- How do you wrap a model call in a stable, testable user-facing feature?
- How do you design inputs, outputs, failure states, and cost boundaries?
- When should you add retrieval, tools, or a workflow instead of continuing to pile on prompts?
- After launch, how do you know where the application fails and why it slows down?

## Prerequisites

You should know Python, HTTP, JSON, and Git, and be able to run services from the command line. Understand functions, modules, exceptions, and basic testing. If you lack these skills, first complete the small project in [AI-Assisted Software Development](../ai-assisted-software-development/GitHub-Copilot-App.md).

## Positioning and Boundaries

LLM application development connects model capabilities with software systems: managing prompts and context, parsing structured results, handling timeouts and retries, recording runtime data, and controlling cost. It is neither “finish by writing one prompt” nor training a model from the first line of code.

This guide uses an original Chinese-language methodology and recommends Microsoft's Generative AI for Beginners as a project reference. Examples are not tied to a single provider, avoiding coupling between application logic and one company's API. Specific models, prices, quotas, and regional availability change quickly; rely on current official documentation and actual billing.

## Running Example: Course Knowledge Assistant

The Course Knowledge Assistant receives a question about a course, finds evidence in the course materials, and generates an answer with sources. It passes through five independently acceptable stages:

1. **Model-only version**: answers using only model knowledge to establish a baseline without materials.
2. **Retrieval version**: uses keyword or vector retrieval to find materials and places evidence in the context.
3. **Agent version**: lets the model decide whether to retrieve, which materials are needed, and then generate an answer.
4. **Evaluation version**: uses `KZ-eval-v1` from the [fixed evaluation set v1](../ai-and-llm-foundations/ai-and-llm-foundations.md) to check correctness, citations, refusal, cost, and latency; the initial E01–E10 smoke set is only a subset.
5. **Deployment version**: provides a stable API, health checks, observability, rate limiting, and rollback.

Each stage adds only one capability and retains the previous stage's output as a control. When problems appear, this makes it possible to determine whether an improvement came from retrieval, orchestration, or prompt changes.

## Minimal Application Structure

| Module | Responsibility | Responsibility It Should Not Have |
| --- | --- | --- |
| API layer | Validate requests and standardize errors | Directly assemble business prompts |
| Context layer | Select evidence and control length | Silently discard sources |
| Model client | Calls, timeouts, retries | Decide product acceptance criteria |
| Output parser | Validate structure and recover from failures | Pretend invalid JSON succeeded |
| Observability layer | Logs, metrics, correlation identifiers | Record keys and sensitive content |

Establish module boundaries before deciding whether to use a framework. A single-file script can help you understand the call chain, but it should not become the final structure of a production system.

## Development Recommendations

1. Define user inputs, output structure, and failure states first, then confirm the 20 `KZ-eval-v1` questions and their identifiers; the initial run may use only the E01–E10 smoke subset.
2. Run the model-only baseline with fixed materials and record what unsupported answers look like.
3. Define fields, types, and allowed values for model output, and handle parsing failures explicitly.
4. Set limits on timeouts and retries, distinguishing retryable errors from invalid inputs.
5. Put the model client in a separate module to simplify provider replacement, response simulation, and testing.
6. Change one major factor at a time, saving inputs, versions, outputs, and runtime metrics.

## Structured Output and Reliability

Asking a model to generate JSON does not guarantee valid JSON. The application must still verify that fields exist, types are correct, and sources can be resolved. On failure, you may request regeneration, fall back to a fixed format, or tell the user the task cannot be completed, but you must not silently discard the error.

Materials in prompts may also contain malicious instructions. Materials are data to process, not application rules. When tool calls are involved, the program should restrict permitted operations rather than trusting the model to follow written instructions entirely.

## Common Pitfalls

- Substituting a demo chat for application design, with no error states, timeouts, or cost control.
- Adding long prompts, more retrieval results, and stronger tools simultaneously, making it impossible to locate the source of gains.
- Directly concatenating user input and materials while ignoring length limits and prompt injection risks.
- Testing only successful paths without simulating model timeouts, rate limits, and invalid output.
- Hardcoding provider model names in business code, preventing experiment reproduction or smooth replacement.

## Practical Deliverable

Complete the first local stage of the Course Knowledge Assistant: a command line or simple API accepts questions and returns model-only answers, explicit failure states, and runtime logs. Retain the E01–E10 smoke baseline and note that it is a subset of `KZ-eval-v1`. The deliverable should include a configuration example, dependency lock file, tests, and one reproducible run command, with no real keys.

## Course Resources

- [Microsoft Generative AI for Beginners](https://github.com/microsoft/generative-ai-for-beginners)
- [Generative AI for Beginners study guide](Generative-AI-for-Beginners.md)
- [Next step: RAG and Knowledge Engineering](../rag-and-knowledge-engineering/rag-and-knowledge-engineering.md)

## Further Resources

- [Prompt Engineering Guide](https://www.promptingguide.ai/zh): use it to improve specific prompt experiments, not as a substitute for application engineering quality.

## AI-Era Perspective

Model capabilities will be packaged into increasingly inexpensive APIs. Application developers will differentiate themselves through context design, failure recovery, cost awareness, and verification systems. Treating the model as an uncertain external component rather than a deterministic function is the first step toward reliable AI applications.
