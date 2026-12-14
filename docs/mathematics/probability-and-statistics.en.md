# Probability and Mathematical Statistics: Modeling Uncertainty

A two-stage path that builds probability foundations with Harvard STAT 110, then develops statistical inference and model evaluation with MIT 18.05.

## Course Overview

- **Source:** Harvard University, STAT 110 Probability; MIT OpenCourseWare, 18.05 Introduction to Probability and Statistics, archived from Spring 2022
- **Prerequisites:** Functions, elementary algebra, and summation; single-variable calculus may be studied concurrently
- **Language of instruction:** English lectures and exercises
- **Difficulty:** Intermediate
- **Estimated effort:** 130–180 hours according to this guide, including core exercises and simulation projects from both courses
- **Format:** Probability instruction, inference instruction, simulation experiments, and statistical applications

## Course Positioning

Probability studies random phenomena, while mathematical statistics studies how to extract information from data and quantify uncertainty. Together they support distribution assumptions, parameter estimation, and model evaluation in machine learning, as well as experimental design and reliability analysis in engineering. Calling statistical functions is not the same as understanding p-values, confidence intervals, or sampling bias.

STAT 110 organizes probability concepts in a problem-driven way and emphasizes thinking in random variables, relationships among distributions, and story-based probability models. Start with probability axioms, random variables, joint distributions, and limit theorems in STAT 110, then move to sampling, estimation, confidence intervals, hypothesis testing, and regression in MIT 18.05. Review overlapping probability material in 18.05 quickly rather than studying it twice. Both resources support this page's statistical-inference goals.

A common obstacle for independent learners is knowing many formulas without developing probabilistic intuition. First explain the random process, then choose a distribution and formula, and finally check orders of magnitude through simulation. If your calculus foundation is weak, begin with discrete cases and distribution shapes before adding integrals for continuous distributions.

## Learning Objectives

After completing this path, you should be able to:

- Describe random experiments using sample spaces, events, and probability axioms.
- Solve inference problems with conditional probability, the law of total probability, and Bayes' rule.
- Distinguish discrete and continuous random variables, and calculate expectations, variances, and probabilities for common distributions.
- Analyze multiple random variables using joint, marginal, and conditional distributions.
- Explain the assumptions and intuitive meaning of the law of large numbers and the central limit theorem.
- Design a simple sampling or simulation experiment, estimate parameters, and report uncertainty.
- Interpret confidence intervals, hypothesis tests, and p-values correctly without overstating conclusions.

## Core Learning Sequence

| Stage | Topics | Intuition to develop |
| --- | --- | --- |
| 1 | Probability and conditional probability | How new information changes the likelihood of an event |
| 2 | Random variables and distributions | How random outcomes map to numerical values and probability mass |
| 3 | Expectation and variance | Long-run averages and the scale of fluctuations |
| 4 | Joint distributions and covariance | How variables depend on one another and vary together |
| 5 | Sampling and limit theorems | Why sample statistics stabilize and approach normality |
| 6 | MIT 18.05: estimation, testing, and regression | How finite data support conclusions with stated uncertainty |

## Learning Recommendations

1. **Describe the random process before writing formulas.** Specify the experimental steps, random variables, observed data, and the quantity you actually want to estimate.
2. **Give every distribution a story.** Explain when it applies and give a counterexample where it does not.
3. **Combine analytical and simulation exercises.** Use random simulation to check the orders of magnitude for expectations, variances, and limit theorems.
4. **Manage joint distributions with tables.** For small problems, construct a probability table before calculating marginals, conditional probabilities, and independence.
5. **Place statistics back in a data context.** Whenever you explain sampling bias, sample size, or a confidence interval, also state the research question.
6. **Record the boundaries of your conclusions.** Correlation is not causation, and failing to reject the null hypothesis does not prove it true.

## Deliverable

Build a random simulation and statistical inference project. Choose a repeatable random process, such as a queue, a sample survey, or a simple random walk. First define the theoretical probability model, then use a program to generate simulated data.

Include the distribution assumptions, parameter choices, repeated experiments, variation in sample means and variances, and a comparison of theoretical and simulated values. If you add confidence intervals, repeat the sampling process many times and report coverage. Finish with a one-page explanation of the model assumptions, simulation method, discrepancies in the results, and the scope of the conclusions, rather than showing only a plot.

## Common Pitfalls

- Treating probability as a deterministic answer about a single event instead of a long-run frequency across repeated trials.
- Confusing conditional probability with its inverse, or assuming independence without justification.
- Memorizing formulas for common distributions without explaining their parameters or applicable settings.
- Declaring a statistically significant result practically important without checking effect size and sample size.
- Assuming that more simulation runs make the model correct, while ignoring the possibility that its distribution assumptions are wrong.

## AI-Era Perspective

AI systems frequently output scores, probabilities, and prediction intervals, but the numbers they produce are not necessarily well calibrated. Probability and statistics help learners design evaluation samples, interpret uncertainty, and identify data bias. As models participate in generating and filtering data, distinguishing genuine observations, model assumptions, and statistical conclusions becomes increasingly important.

## Official Resources

- [Harvard STAT 110 course homepage](https://stat110.hsites.harvard.edu/): Probability axioms, random variables, distributions, joint distributions, and limit theorems
- [MIT 18.05 Spring 2022 archived course homepage](https://ocw.mit.edu/courses/18-05-introduction-to-probability-and-statistics-spring-2022/): Statistical inference, estimation, hypothesis testing, regression, and related materials

## Next Steps

- Learning algorithms through probability and optimization: [Fundamentals of Artificial Intelligence](../computational-theory-and-ai-foundations/ai-foundations.md)
- Efficient data organization and querying: [Database Systems](../database-systems/database-systems.md)
- Moving from samples to modeling: [Linear Algebra](MIT-18.06-Linear-Algebra.md)
