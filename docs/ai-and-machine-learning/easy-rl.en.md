# RL-101: Easy RL

An introduction to reinforcement learning that combines derivations, algorithm implementations, and exercises.

## Descriptions

- Offered by: The Datawhale open source community tutorial *Easy RL: A Tutorial on Reinforcement Learning* ([course website](https://datawhalechina.github.io/easy-rl/#/)), written by Wang Qi, Yang Yiyuan, and Jiang Ji, with a print edition published by Posts and Telecom Press
- Prerequisites: Comfortable with Python, basic probability (random variables, expectation, conditional probability), linear algebra and calculus, and common deep learning background
- Programming Languages: Python, with code mainly based on PyTorch and Gym
- Difficulty: 🌟🌟🌟
- Estimated Workload: This guide estimates about 60 hours to read through, or more than 100 hours including code and exercises; actual progress depends on your mathematical and deep learning background

## Course Positioning

Reinforcement learning studies how an agent learns through interaction, rewards, and changes in behavior. It differs from supervised learning with fixed labels and unsupervised learning that finds structure in a data distribution. You need to understand states, actions, rewards, transitions, and policies together before deciding why an algorithm works.

Easy RL is Chinese-language, systematic, and exercise-backed. It began as an organized expansion of material from Hung-yi Lee's deep reinforcement learning course and lecture notes by Bolei Zhou, David Silver, and others, turning abrupt video derivations into coherent chapters. It connects intuition, equations, and implementation, making it a useful main text before deeper study rather than a survey of the latest algorithms.

Dependencies and code interfaces may change as the projects evolve. Follow the official repository's instructions and record the versions you actually use. Experienced readers can select later chapters by interest, but beginners should not skip tabular methods and move directly to complex algorithms.

## Learning Outcomes

After completing the tutorial, you should be able to:

- Describe a reinforcement learning problem using states, actions, rewards, transitions, and policies.
- Derive policy evaluation and policy improvement from Bellman equations.
- Implement and debug basic Q-learning, DQN, and PPO.
- Distinguish value methods, policy gradients, and Actor-Critic at a conceptual level.
- Design reproducible experiments and compare results using baselines, learning curves, and multiple seeds.
- Recognize common problems in reward design, exploration, and training stability.

## Content Map

| Stage | Content | Suggested artifact |
| --- | --- | --- |
| Foundations | Learning paradigms, MP/MRP/MDP, returns, Bellman equations | Describe an MDP in your own words |
| Tabular methods | Policy evaluation, improvement, Sarsa, Q-learning | Implement tabular control in a small discrete environment |
| Preparation for deep RL | Neural networks, gradient descent, function approximation | Review and run a minimal training loop |
| Value methods | DQN, target networks, experience replay, variants | Reproduce DQN and record key hyperparameters |
| Policy methods | Policy gradients, Actor-Critic, DDPG, PPO | Compare policy and value method outputs |
| Practical topics | Sparse rewards, imitation learning, and related problems | Write an experiment plan for one problem |

The sequence establishes shared language before adding algorithmic complexity. Later chapters are relatively independent and can be organized around a practical problem, but each reading should return to earlier definitions to check assumptions.

## Learning Recommendations

1. Read chapters 1-3 first and understand Markov decision processes, Bellman equations, and temporal difference before starting deep reinforcement learning.
2. After each algorithm, compare random, Q-learning, DQN, or PPO performance in the same environment and record curves and hyperparameters.
3. Complete at least one Q-learning, DQN, and PPO experiment, observing exploration, target networks, or advantage estimation respectively.
4. Work through the chapter exercises. When stuck on an equation, return to the definitions or compare the video explanations linked by the course.
5. Fix random seeds and record dependency versions. When training fails, inspect reward scaling, exploration, and termination conditions first.
6. At the end of each stage, write a one-page note answering: problem, assumptions, algorithm, evidence, and limitations.

## Recommended Experiment Sequence

1. **Environment baseline**: Run a random policy and record average return, episode length, and reward distribution.
2. **Tabular control**: Implement Q-learning in a small discrete environment and confirm that it learns a stable policy.
3. **Discrete deep control**: Reproduce the problem with DQN and compare sample efficiency and tuning cost.
4. **Policy optimization**: Run PPO and observe how advantage estimation, clipping range, and batch size affect stability.
5. **Repeated runs**: Repeat key results with at least three random seeds instead of showing only the best run.
6. **Failure review**: Keep one non-converging case and explain which assumptions you checked and how you corrected them.

If time or compute is limited, reduce the number of algorithms but keep the baseline and repeated runs. A small reproducible experiment teaches more than a large model you cannot explain.

## Experiment Record Template

Record at least the following fields for every experiment.

| Field | What to record |
| --- | --- |
| Problem definition | States, actions, rewards, termination, success criteria |
| Code version | Repository, commit, or local version identifier |
| Runtime | Actual Python, PyTorch, Gym, and related versions |
| Randomness | Environment, model, and sampling seeds |
| Training configuration | Learning rate, batch size, discount, exploration settings |
| Evaluation method | Training or separate evaluation, episode count, metric definitions |
| Evidence | Learning curves, average return, failures, raw logs |
| Limitations | Single runs, environment bias, uncontrolled variables, compute limits |

The template is not paperwork. It makes results auditable. A curve without versions and evaluation conditions cannot show whether an improvement came from the algorithm or chance.

## Practical Deliverable

Complete a reproducible reinforcement learning experiment in a recommended or self-selected Gym environment. Include a training script, configuration, learning curves, and a results discussion. Compare a random policy with at least one learning algorithm, explain improvements or limitations against the baseline, and describe at least one failed run and how you investigated it.

## Common Pitfalls

- Reading equations and code without running experiments, ignoring reward scaling, exploration decay, and sample efficiency.
- Skipping MDPs, Bellman equations, and temporal difference while memorizing deep RL structures.
- Treating one training curve as an algorithm comparison without a baseline under the same conditions.
- Reporting success without saying whether metrics came from training data or separate policy evaluation.
- Abandoning an experiment after an interface change instead of checking the official repository and environment configuration.

## Course Resources

- [Course website](https://datawhalechina.github.io/easy-rl/#/)
- [Official GitHub repository](https://github.com/datawhalechina/easy-rl)
- Recordings: The material can be paired with Hung-yi Lee's open deep reinforcement learning course; the site itself is mainly text and figures
- Textbook: *Easy RL: A Tutorial on Reinforcement Learning* (Posts and Telecom Press); the electronic version can be read online for free
- Assignments: Each chapter includes exercises and solutions, complemented by algorithm implementations and experiment code in the official repository

## Further Reading

- [Sutton and Barto, Reinforcement Learning: An Introduction](http://incompleteideas.net/book/the-book-2nd.html), a classic theoretical reference used by the tutorial, is suitable after building the foundations.

## AI Perspective

Large language models can generate reward functions, environment code, and training scripts from natural-language goals, lowering the cost of starting an experiment. They cannot replace judgment about exploration, credit assignment, and distribution shift. The value of this tutorial is learning to inspect agent-generated implementations, recognize misleading improvements, and turn exploration into verifiable experiments.
