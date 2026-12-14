# Calculus: The Mathematical Language of Change and Optimization

A single-variable calculus course centered on MIT 18.01SC, building intuition and computational skill across limits, derivatives, integrals, and approximation.

## Course Overview

- **Source:** MIT OpenCourseWare, 18.01SC Single Variable Calculus
- **Prerequisites:** Functions, trigonometry, exponentials and logarithms, and basic analytic geometry
- **Language of instruction:** English; Chinese textbooks and notes can be used as supplements
- **Difficulty:** Intermediate
- **Estimated effort:** 90–120 hours according to this guide, including problem sets and projects
- **Materials:** Lecture videos, notes, problem sets, and recitation materials

## Course Positioning

Calculus studies continuous change. Derivatives describe instantaneous rates of change, integrals accumulate small quantities into a total, and the fundamental theorem of calculus connects the two. For computer science learners, these ideas are more than mathematical training: they underpin gradient descent, probability density, loss functions, and numerical methods.

MIT 18.01SC's public materials emphasize geometric intuition, derivations, and problem solving. Begin with graphs and physical quantities to build intuition, then return to definitions to verify conclusions. The course does not require advanced proof techniques in advance, but it uses algebraic manipulation frequently. If your function foundations are weak, fill those gaps alongside the course.

This page covers single-variable calculus. It does not squeeze multivariable calculus, differential equations, and advanced integration techniques into an introductory path. After mastering the core topics, add multivariable material according to your later work in linear algebra, machine learning, or signal processing rather than extending the prerequisites indefinitely in the name of learning all of mathematics.

For independent study, assess each topic using four criteria: definition, computation, interpretation, and verification. If you can perform a calculation but cannot explain its assumptions or the meaning of its result, return to the geometric picture or a concrete problem to strengthen your intuition.

## Learning Objectives

After completing the course, you should be able to:

- Use limits to explain a function's behavior near a point and identify common discontinuities.
- Understand derivatives both from the definition and computationally, and apply the basic differentiation rules.
- Apply the chain rule to composite functions and explain related-rate problems.
- Use the mean value theorem, monotonicity, and concavity to analyze graphs.
- Evaluate definite integrals and explain their interpretations in terms of area, accumulated quantity, and averages.
- Understand Taylor expansions as a tool for local approximation and estimate the error of a simple approximation.

## Core Learning Sequence

| Stage | Topics | Self-check question |
| --- | --- | --- |
| 1 | Limits and continuity | Can you distinguish a limit, a function value, and a one-sided limit? |
| 2 | Derivatives and differentiation rules | Can you derive the derivative of a simple function from its definition? |
| 3 | Chain rule and applications | Can you explain why rates of change multiply for a composite function? |
| 4 | Function analysis and optimization | Can you use derivatives to identify extrema and characterize a graph's shape? |
| 5 | Integrals and the fundamental theorem | Can you explain how an integral arises from accumulated quantity? |
| 6 | Integration applications and series | Can you formulate area, volume, and approximation problems as integrals? |

## Learning Recommendations

1. **Draw before calculating.** When learning a concept, first sketch the function or geometric region, identify what the variables represent, and only then select a formula.
2. **Write out key derivations by hand.** Independently derive the definition of the derivative, the chain rule, and the fundamental theorem of calculus rather than only memorizing formulas.
3. **Study by topic, not by completed lecture count.** For each topic, complete a basic exercise, a conceptual question, and an application, and record the kinds of mistakes you make.
4. **Use numerical computation to build intuition.** Calculate difference quotients and Riemann sums in a spreadsheet or small program, then observe how they change with step size.
5. **Keep a mistake and counterexample log.** Record removable discontinuities, nondifferentiable points, and incorrect integral setups, explaining why each error occurred.
6. **Limit time spent on prerequisites.** Once you have the core material, move on to linear algebra, probability, or algorithms; later courses will provide new settings for practice.

## Deliverable

Write a report on function behavior and local approximation. Choose a function you define yourself or obtain from real data, include its graph, key points, and derivative and integral calculations, and approximate it with a Taylor expansion near a chosen point.

Compare the approximations at different orders or step sizes, describe how the error changes, and explain your results. Python, a spreadsheet, or a calculator may help, but you must explain the formulas, assumptions, and conclusions yourself. The report should reveal connections between concepts rather than merely list calculations.

## Common Pitfalls

- Equating calculus with differentiation and integration tricks while ignoring definitions, geometric meaning, and applicability conditions.
- Reading solutions without understanding the steps, then being unable to choose a method for a new problem.
- Ignoring the domain, continuity, or boundary conditions and applying a formula mechanically.
- Drawing the wrong region or choosing the wrong integration variable in an application.
- Trying to master every advanced integration technique before beginning programming and systems study.

## AI-Era Perspective

AI can generate derivations, explain problems, and support numerical experiments, but learners remain responsible for stating assumptions, checking symbolic results, and judging whether approximations are reasonable. Calculus cultivates a verifiable way of thinking: model change, answer a concrete question with derivatives or integrals, then test the conclusion against boundary cases and numerical results. Automatic differentiation does not make this ability less valuable.

## Official Resources

- [MIT 18.01SC course homepage](https://ocw.mit.edu/courses/18-01sc-single-variable-calculus-fall-2010/): A unified entry point for lecture videos, notes, problem sets, and recitation materials

## Next Steps

- Discrete structures and proof: [Discrete Mathematics](discrete-mathematics.md)
- Probability distributions and statistical inference: [Probability and Mathematical Statistics](probability-and-statistics.md)
- Matrices, spaces, and linear transformations: [MIT 18.06 Linear Algebra](MIT-18.06-Linear-Algebra.md)
