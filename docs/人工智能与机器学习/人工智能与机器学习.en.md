# Artificial Intelligence and Machine Learning

Build a foundation in general machine learning and deep learning first, then use Easy RL to enter reinforcement learning or move on to large-model systems and training through CS336.

## Core Questions

This field studies how systems improve their behavior through data and interaction. Core questions include which tasks are better suited to learning than to hand-written rules, how training data and objective functions shape model behavior, how models should be evaluated on new data, and what trade-offs arise between training, inference, and deployment.

Machine learning is not simply a matter of calling a model API. Before choosing an algorithm, you need to define the inputs, outputs, success metrics, data sources, and cost of failure. A model that performs better on average may still be unusable in critical settings.

## Prerequisites

- Proficiency with Python, including the ability to organize data-processing, training, and evaluation scripts.
- Foundations in linear algebra, calculus, probability, and statistical inference.
- An understanding of common data structures, algorithmic complexity, and basic experimental design.
- Familiarity with neural networks, backpropagation, optimization, and regularization.
- The ability to use Git to manage code and record experiment environments and random seeds.

If your mathematical or deep learning foundations are weak, fill those gaps first. Do not mistake debugging framework errors for understanding models.

## How This Specialization Fits

This is a specialization overview, not a complete course syllabus. Easy RL is an introductory course for reinforcement learning, not a general introduction to machine learning; complete general machine learning and deep learning foundations before starting it. CS336 is an advanced course on large language models. It is not a starting point for beginners, and Easy RL is not its prerequisite.

This is an elective path for learners interested in model research, algorithm implementation, or intelligent systems development. If your goal is only to build applications with existing models, prioritize the AI engineering path rather than immediately undertaking full model training.

## Learning Entry Points and Main Course

### Introductory Entry Point: Easy RL

[Easy RL](easy-rl.md) remains the introductory course for reinforcement learning. Before starting, you should master general machine learning and deep learning foundations, including neural networks, backpropagation, gradient descent, and basic optimization. The course builds intuition about reinforcement learning through Markov decision processes, value methods, policy gradients, and deep reinforcement learning.

You should complete reproducible experiments rather than only read formulas. Start by comparing random and learned policies, then analyze exploration, reward design, and evaluation conditions.

### Advanced Main Course: Stanford CS336

[Stanford CS336: Language Modeling from Scratch](https://cs336.stanford.edu/) is the advanced main course recommended by this guide. Built around implementing language models from scratch, it connects model architecture, training systems, data, optimization, and evaluation to help learners understand the engineering and algorithmic choices behind model results.

It is an advanced course, not an introduction to AI. Its projects and training compute requirements are substantial. Before starting, check the current official instructions, prerequisites, and runtime requirements, and do not assume that all materials include complete Chinese subtitles.

## Deeper Prerequisites for CS336

The recommended sequence for CS336 is general machine learning and deep learning foundations, then an independently implemented small Transformer training task, and finally CS336 itself. Easy RL belongs to the reinforcement learning branch and is not a required step in this sequence.

- Solid general machine learning and deep learning foundations, not just experience calling existing APIs.
- The ability to independently implement a Transformer training pipeline and understand tokenization, attention, loss, and optimization.
- Familiarity with PyTorch or an equivalent framework, including automatic differentiation, tensor operations, and the GPU programming model.
- Probability, linear algebra, and optimization, with the ability to derive attention, loss functions, and gradients.
- Data structures, algorithms, and software engineering skills sufficient to diagnose training and performance problems.
- The ability to read papers, design ablation studies, and compare results using reliable metrics.

If you do not yet have these capabilities, first complete general machine learning and deep learning foundations, then independently implement a small Transformer training task, and only then decide whether to take CS336. Easy RL is an optional reinforcement learning branch, not a prerequisite for CS336.

## Suggested Order of Action

1. Complete general machine learning and deep learning foundations first, aligning your mathematical, programming, and model-training vocabulary.
2. If you choose reinforcement learning, complete a small environment experiment through Easy RL. If your goal is large models, you can skip Easy RL for now.
3. If you aim to take CS336, independently implement a small Transformer training task and record failed attempts.
4. Read the current CS336 syllabus and check each prerequisite and project requirement.
5. Once you begin advanced study, test one hypothesis per change and retain the original experiment records.

## Concrete Project

Complete a reproducible reinforcement learning or small language modeling experiment. The project should include a problem definition, a description of the data or environment, a baseline, training code, configuration, an evaluation script, and a results report.

Evaluation should use multiple random seeds, report averages and variation, and analyze one failed experiment. The project does not need to pursue large-scale training, but a third party must be able to understand the hypothesis, reproduce the process, and judge whether the evidence supports the conclusions.

## Perspective in the AI Era

AI can help generate model code, experiment configurations, figures, and explanations of papers, but it can also produce plausible-looking results that cannot be reproduced. A learner's core value lies in defining the right problem, checking for data leakage, identifying evaluation bias, and explaining why a model works or fails.

Large-model applications increasingly require an understanding of both model capabilities and system limitations. Even if you primarily use existing models in the future, this training and evaluation experience will help you judge when to fine-tune, when to retrieve, and when to reject automation.

## How to Tell Whether This Fits You

- You are willing to derive formulas and test your understanding through experiments.
- You can accept failed training runs and uncertainty in tuning rather than focusing only on quick demos.
- You want to understand model internals rather than only combine APIs.
- You can keep iterating on one problem instead of constantly chasing new technical terms.

## Common Pitfalls

- Equating the ability to call a model API with mastery of machine learning.
- Entering CS336 without mathematical and deep learning foundations.
- Showing only the best training run without reporting random variation and failure conditions.
- Blindly scaling models while ignoring data quality, evaluation metrics, and compute costs.

## Official Resources

- [Stanford CS336: Language Modeling from Scratch](https://cs336.stanford.edu/)
