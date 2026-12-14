# Agent Engineering

A practical guide to building controllable agents around state, tools, planning, and failure recovery.

## Core Questions

- How does an agent differ from a single model call or a fixed workflow?
- How should a model choose tools, and how should a program restrict what it can do?
- Why can loops, state, and memory cause loss of control, repetition, or high costs?
- How do you validate a system that “decides its next step itself”?

## Prerequisites

You should know Python, JSON, APIs, and basic testing, and understand structured output, timeouts, and logging. First complete the RAG experiment to understand the uncertain evidence returned by tools. If you have only written prompts and never debugged a program, cover application development fundamentals first.

## Positioning and Boundaries

An agent selects actions based on current state, calls tools, observes results, and continues. Compared with a fixed workflow, it is more flexible; compared with a single answer, it must manage multi-step state, permissions, cost, and termination conditions. Flexibility comes at the price of lower predictability and greater difficulty proving reliability.

Not every task needs an agent. When steps are explicit, ordinary code or a fixed workflow is cheaper and more stable. Introduce model decisions only when task branches genuinely depend on runtime results and cannot be specified in advance. This guide discusses engineering controls; it does not treat “autonomy” as a goal where more is always better.

## Running Example: Course Knowledge Assistant

The Course Knowledge Assistant evolves from a fixed RAG workflow into a bounded agent. Evaluation continues to use `KZ-eval-v1` from the [fixed evaluation set v1](../ai-and-llm-foundations/ai-and-llm-foundations.md): E01–E10 involve direct evidence from a single passage, E11–E15 require synthesizing evidence from multiple passages, and E16–E20 have no answer. For cross-section questions, the model may propose retrieval parameters such as course names and keywords; the program performs retrieval and returns evidence, after which the model decides whether to search again or generate an answer. Only read-only retrieval and citation checks are permitted; the agent may not modify materials or execute arbitrary code.

## The Agent Loop

1. Receive the goal and check user permissions and task scope.
2. Select a tool or request additional information based on the goal and current state.
3. Have the program validate parameters, permissions, budget, and step limits.
4. Execute the tool and save structured results and errors.
5. Update state and decide whether to finish, retry, or terminate.
6. Return the result, sources, executed steps, and unresolved issues.

The loop must have a maximum step count, total timeout, tool-call limit, and cost budget. At a boundary, return an explainable partial result rather than retrying indefinitely.

## State and Tool Contracts

State must include at least the user's goal, completed steps, evidence, errors, and remaining budget. Do not treat the entire chat history as the only memory; save structured records that support recovery and review.

Every tool needs a name, purpose, parameter schema, permissions, timeout, and error format. Tool return values are external data and may contain errors or malicious instructions. The program must enforce capability boundaries, for example by allowing queries only against specified courses rather than letting the model construct arbitrary file paths.

## Planning and Reflection

The model may generate a plan first, but the plan must adapt to tool results. Reflection is not simply asking “Do you think you got it right?” repeatedly. It should identify gaps based on evidence, such as a missing section or an unverified citation, and propose bounded next steps.

Multiple model calls increase latency and cost and can amplify errors. Continue using code for frequent, deterministic steps; delegate only decisions with genuine branches to the model. Separate generator and checker roles when necessary, but the checker also requires verification.

## Learning Recommendations

1. Write the fixed-workflow version of the Course Knowledge Assistant first and mark the branches that genuinely require dynamic decisions.
2. Define parameter validation, permissions, timeouts, and error structures for every tool.
3. Test the state machine and termination logic with recorded data and replay before using a real model.
4. Add failure scenarios such as no results, tool timeouts, repeated calls, and malicious materials.
5. Compare agent and fixed-workflow quality, cost, and latency on the same question set.
6. Retain complete execution traces to locate failures in planning, tools, or state updates.

## Common Pitfalls

- Turning every task into an agent while ignoring that fixed code is more reliable and cheaper.
- Granting excessive tool permissions and relying only on prompts to restrict operations.
- Allowing loops to run out of control without step, timeout, or cost limits.
- Continuing to generate after a tool error, pretending evidence was obtained.
- Treating longer execution traces as better results without comparing against a baseline.

## Practical Deliverable

Submit a bounded Course Knowledge Agent containing tool contracts, state records, maximum steps and budget, replay records for all 20 `KZ-eval-v1` questions, and a failure recovery plan. Reuse the same `case_id`, `split`, `corpus_version`, and lineage fields without new sampling or renumbering. Demonstrate at least three properties: the agent stops without evidence, tool failures do not fabricate success, and repeated questions do not trigger infinite loops.

## Course Resources

- [Hugging Face Agents Course: Chinese entry point](https://huggingface.co/learn/agents-course/zh-CN/unit0/introduction)
- [RAG and Knowledge Engineering](../rag-and-knowledge-engineering/rag-and-knowledge-engineering.md)
- [Next step: AI Evaluation and Observability](../ai-evaluation-and-observability/ai-evaluation-and-observability.md)

## Further Resources

- [Hugging Face Agents Course: English entry point](https://huggingface.co/learn/agents-course/unit0/introduction): Chinese translations may lag; check current documentation for code and tool differences.

## AI-Era Perspective

Agents turn models from content generators into action decision-makers, expanding risk from incorrect text to real side effects. The key future capability is designing bounded autonomy: clear goals, controlled tools, recoverable state, auditable results, and always knowing when to hand control back to a human.
