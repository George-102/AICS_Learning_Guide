# AI Application Deployment Engineering

A deployment guide covering local inference, service APIs, resource management, gradual rollout, and rollback.

## Core Questions

- What stability, security, and cost capabilities must be added to turn a script into a service?
- How do bottlenecks differ between local inference and served inference?
- How should versions of models, prompts, retrieval, and dependencies be managed?
- After release, how do you roll out gradually, observe, roll back, and control costs?

## Prerequisites

You should know Python, basic Linux commands, Git, HTTP, and automated testing, and understand processes, memory, logs, and environment variables. Complete at least one closed loop from the application, RAG, agent, or evaluation chapters; deploying without evaluation is not recommended.

## Positioning and Boundaries

Deployment engineering turns experimental scripts into runnable, observable, recoverable services. It involves resource allocation, concurrency, timeouts, health checks, secrets, capacity, and release strategy. This guide focuses on concepts and verification methods, not a particular cloud platform or inference engine.

GPUs, hosted models, and cloud resources may incur charges, and local execution is also constrained by hardware and drivers. Check current official documentation for specific hardware requirements, framework support, and prices. Do not treat configurations in course examples as universal performance promises.

## Running Example: Course Knowledge Assistant

The Course Knowledge Assistant is deployed as a stateless Q&A API, with the model client and retrieval index independently replaceable. Before deployment, establish a baseline using all 20 questions in `KZ-eval-v1` from the [fixed evaluation set v1](../ai-and-llm-foundations/ai-and-llm-foundations.md); the E01–E10 smoke subset is only for quick checks. At release, validate quality and cost on a small percentage of traffic and roll back to the previous version if anomalies appear. Treat the model files, prompt, retrieval configuration, and application version as one traceable release record, reusing the same case identifiers, splits, and lineage fields.

## Deployment Layers

| Layer | Concerns | Verification Method |
| --- | --- | --- |
| Local execution | Dependencies, model, configuration | Start in a clean environment by following instructions |
| Service API | Validation, timeouts, concurrency | Normal and abnormal request tests |
| Inference resources | GPU memory, batching, throughput | Load tests and resource records |
| Data and index | Versions, permissions, updates | Rebuild and consistency checks |
| Release operations | Gradual rollout, monitoring, rollback | Drills and version comparisons |

## Inference Performance

Measure the baseline before optimizing. Record request input length, output length, concurrency, time to first token, total latency, throughput, and memory usage. Metrics may conflict, so choose objectives based on user experience and budget.

Common directions include reducing ineffective context, controlling output length, caching stable results, batching requests, and using a serving inference engine. Caching must account for materials updates and permission isolation; one user's answer must not be returned directly to another user. Quantization or changing models may reduce cost but also affect quality, so evaluation must be rerun.

## Service Reliability

- Set timeouts, limited retries, and circuit breakers for model and retrieval calls to prevent failures from spreading.
- Provide readiness and liveness checks to distinguish a process that is still running from a service that is unavailable.
- Limit request size, concurrency, and cost budgets to protect shared resources.
- Inject secrets through environment variables or a secrets management system, not images or logs.
- Apply input and prompt-injection boundary controls to external materials.
- Preserve structured errors and correlation identifiers without recording sensitive content.

Stateless design helps horizontal scaling, but indexes, sessions, and caches may still hold state. Identify the bottleneck before scaling; simply adding replicas is not enough.

## Release and Rollback

A release package should include the application version, model identifier, prompt version, dependency lock, and index version. Run offline evaluation first, then validate on a small amount of traffic while observing quality, latency, errors, and cost. Rollback must cover more than the application; confirm model and index compatibility as well.

Rehearse rollback before launch and confirm that data migrations are reversible or have a compatibility plan. Set retention periods before deleting old models and indexes so resources remain available for rollback.

## Learning Recommendations

1. Package the Course Knowledge Assistant as a local service first, adding configuration, health checks, and error responses.
2. Use a simulated model client for stress tests to avoid uncertain charges from real external calls.
3. Record latency, resources, and error rates at different concurrency levels and input lengths.
4. Fix the evaluation set and compare quality and cost before and after at least one optimization.
5. Rehearse gradual rollout, alerts, and rollback, saving actual commands and results.
6. Write a runbook covering startup, shutdown, troubleshooting, secret rotation, and recovery.

## Common Pitfalls

- Assuming that working on a laptop proves service reliability, without concurrency, timeout, or recovery design.
- Optimizing only average latency while ignoring long-tail requests and initial waiting time.
- Caching without regard for permissions or materials versions, producing stale or unauthorized answers.
- Launching without evaluation, then monitoring only CPU and memory.
- Having no rollback plan, or rolling back the application while leaving an incompatible index.

## Practical Deliverable

Submit a Course Knowledge Assistant deployment package containing a local service, evaluation baseline, load test records, gradual rollout plan, monitoring items, secret management instructions, and one rollback drill. State resource requirements and possible charges, and include no real credentials.

## Course Resources

- [DeepLearning.AI: Fast and Efficient LLM Inference with vLLM](https://www.deeplearning.ai/courses/fast-and-efficient-llm-inference-with-vllm/): check the course page for access and certificate policies.
- [vLLM Recipes](https://recipes.vllm.ai/): validate specific configurations against the current version and hardware.
- [AI Evaluation and Observability](../ai-evaluation-and-observability/ai-evaluation-and-observability.md)

## Further Resources

- [Docker](../tools-and-skills/Docker.md): understand container boundaries before discussing images, orchestration, and release.

## AI-Era Perspective

AI applications are affected by both model uncertainty and software system reliability, making deployment the convergence point for quality, cost, and security. A mature AI service is not a demo. It is an engineering system that can be observed, constrained, and recovered for any version, anomaly, or traffic change.
