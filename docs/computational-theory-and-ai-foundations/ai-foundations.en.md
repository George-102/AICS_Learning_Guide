# Fundamentals of Artificial Intelligence: From Search and Reasoning to Sequential Decision-Making

A path that establishes classical AI foundations with Berkeley CS188, then connects them to probability, machine learning, and modern large models.

## Core Questions

Foundational AI studies how programs can represent knowledge, search solution spaces, handle uncertainty, and make decisions. The central questions include how to represent a problem's state, how search can guarantee optimality, how probabilistic reasoning can use evidence, and how an agent can learn a policy in a sequential environment.

## Prerequisites

- Python programming, including recursion, queues, trees, and graphs
- Elementary probability, including conditional probability, Bayes' rule, and expectation
- Basic vector and matrix operations from linear algebra
- Foundational algorithm-complexity analysis and debugging skills

## Learning Sequence

| Order | Resource | Focus | Suggested effort |
| --- | --- | --- | --- |
| 1 | [Probability and Mathematical Statistics](../mathematics/probability-and-statistics.md) | Uncertainty and random variables | 40–60 hours of review |
| 2 | [CS61B Data Structures](../data-structures-and-algorithms/CS61B-Data-Structures.md) | Search, trees, graphs, and complexity | 60–90 hours of review |
| 3 | Berkeley CS188 | Classical AI problems and algorithms | 90–130 hours |
| 4 | Modern models and engineering methods | Large models and agent engineering | Follow-up courses |

CS188's classical AI material is neither a history of large models nor an introduction to deep learning frameworks. It provides a precise foundation for search, reasoning, planning, and decision-making, ideas still used in games, robotics, operations research, and agent design.

## Path Positioning

Berkeley CS188 centers on AI problem solving and covers search, adversarial search, constraint satisfaction, probabilistic inference, Markov decision processes, and introductory reinforcement learning. Its projects place algorithms in runnable environments, making it suitable for developing modeling and evaluation skills.

This path complements later modern LLM material. Classical methods emphasize explicit states, rules, and provable properties, while large models learn representations and generation capabilities from data. Master problem modeling, search, and reasoning before moving to neural networks and large models, so that you do not equate all of AI with prompt design.

## Key Skills

- Translate real problems into states, actions, goals, and constraints.
- Compare the guarantees and costs of uninformed search, heuristic search, and adversarial search.
- Solve satisfaction problems using constraint propagation and backtracking.
- Construct Bayesian networks and explain inference results.
- Define sequential decisions in terms of states, actions, rewards, and transitions.
- Design evaluation metrics that distinguish algorithm quality from implementation errors.

## Deliverable

Build a runnable classical agent project. You may choose grid pathfinding, constraint scheduling, a simplified game, or a sequential decision task, but you must define the state space, action set, goal, and evaluation method.

Include a model definition, algorithm pseudocode, a baseline, test scenarios, and an analysis of results. A search project should compare heuristics or policies; a constraint project should document propagation and backtracking; a decision project should explain the reward and the training or planning process. Finish by explaining why the algorithm works and under what conditions it fails.

## Common Pitfalls

- Equating foundational AI with calling a large-model API while skipping search and reasoning.
- Implementing an algorithm without defining states, actions, goals, or evaluation metrics.
- Treating a heuristic as a correctness guarantee without analyzing admissibility and consistency.
- Omitting a baseline, making it impossible to tell whether an improvement comes from the algorithm.
- Introducing unstated assumptions into a reward or probabilistic model.

## AI-Era Perspective

Modern generative AI has not made classical methods obsolete. Tool calling requires planning, complex tasks require search, constraint satisfaction requires reasoning, and agents require sequential decision-making. CS188's modeling mindset helps developers decide when to use an explicit algorithm and when to use a learned model, and it supports interpretable evaluation and verification mechanisms for AI systems.

## Official Resources

- [Berkeley CS188 course homepage](https://inst.eecs.berkeley.edu/~cs188/)
- [CS188 Artificial Intelligence textbook](https://inst.eecs.berkeley.edu/~cs188/textbook/)
