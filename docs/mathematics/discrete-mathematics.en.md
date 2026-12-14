# Discrete Mathematics: From Logic and Sets to Structural Proofs

A proof-centered course based on Stanford CS103's discrete-structures materials, developing the precise expressive skills needed for algorithms, programs, and system design.

## Course Overview

- **Source:** Stanford University, CS103 Mathematical Foundations of Computing; official archived materials supplement the coverage of relations
- **Prerequisites:** This guide's self-study adaptation requires high-school algebra and basic programming; official CS103 requires CS106B / CS106X or equivalent programming background, either completed or concurrent
- **Language of instruction:** English materials
- **Difficulty:** Intermediate to advanced
- **Estimated effort:** 80–120 hours according to this guide, including proof exercises
- **Format:** Assigned readings, proof writing, and exercises in logic and discrete structures

## Course Positioning

Discrete mathematics deals with finite or countable objects. Logic, sets, functions, relations, and graph theory may appear to be separate chapters, but they train a shared ability: turning vague statements into precise definitions and then giving unambiguous arguments. They form a common foundation for data structures, algorithm analysis, databases, compilers, and computability theory.

CS103 covers discrete mathematics, automata, and computability together. This page is an adaptation for independent learners, not a replacement for the official prerequisites: it primarily uses the current materials on logic, sets, proofs, functions, graphs, and induction. For relations, which the current materials do not develop, it supplements them with official archived notes. The archive explicitly lists relation lectures but does not list partial orders as a separate topic, so partial orders are treated here as an extension of relation properties rather than as an official standalone lecture. Computability and complexity are organized separately in [Computability Theory](../computational-theory/computational-theory.md), avoiding the misconception that discrete mathematics consists only of graph theory and combinatorics.

CS103's proof training is more demanding than that of a typical discrete mathematics textbook. Independent learners must check not only the final answer but also the definitions, quantifiers, inference chain, and presentation. If your experience is mainly computational, the beginning may feel unfamiliar. That adjustment usually reflects a change in standards of expression, not a sudden increase in mathematical depth.

## Learning Objectives

After completing this path, you should be able to:

- Translate statements from natural language into logical expressions, handling quantifiers and negation correctly.
- Construct basic arguments using direct proof, proof by contradiction, and proof by contrapositive.
- Distinguish functions, injections, surjections, and bijections, and prove simple function properties.
- Describe relations, equivalence relations, and partial orders, and determine their basic properties.
- Model simple problems with graphs, trees, degree, paths, and connectivity.
- Apply mathematical and strong induction to prove properties of recursive structures and algorithms.
- Choose an appropriate counting method for elementary combinatorial problems and explain whether the classification double-counts or omits cases.

## Core Topics

| Topic | Key skills | Later uses |
| --- | --- | --- |
| Propositional and predicate logic | Truth, implication, quantifiers, negation | Specifications, program assertions, database queries |
| Sets and functions | Set operations, mapping properties | Types, relational models, algorithm definitions |
| Proof methods | Direct, contradiction, contrapositive, induction | Algorithm correctness, complexity proofs |
| Relations and graphs | Equivalence, partial orders, paths, trees; archived materials supplement relations, with partial orders as an extension | State spaces, dependencies, data structures |
| Combinatorial counting | Sums and products, pigeonhole principle, elementary counting | Probability, algorithm analysis, complexity estimates |

## Learning Recommendations

1. **Read definitions before examples.** Restate each definition in your own words, then give one example that satisfies it and one that does not.
2. **Give quantifiers an explicit structure.** For statements involving all or exists, identify variable ranges and dependencies before writing the proof.
3. **Write one short proof each day.** Check the result under the headings assumptions, goal, reasoning, and conclusion so that the proof is more than an answer.
4. **Draw abstract relationships.** Sketch functions, equivalence classes, trees, and dependencies, and check whether the drawing exposes a counterexample.
5. **Pair recursive programs with induction.** For every recursive procedure, try to state the base case and inductive step.
6. **Reuse the tools in algorithm problems.** After graph theory, analyze search and shortest paths; after induction, analyze recursive algorithms.

## Deliverable

Produce a mathematical modeling report on a small dependency system. Choose a course prerequisite structure, dependencies among project tasks, or file inclusion relationships. Define the objects and relation, draw a directed graph, and describe key properties using sets and logic.

Include at least one analysis of an equivalence relation or partial order, one conclusion about connectivity or reachability, and one rigorous proof. You might use induction to establish a property of a class of graphs or analyze how a transitive closure is constructed. A reader should be able to verify every conclusion from the definitions and graph alone.

## Common Pitfalls

- Treating discrete mathematics as terminology memorization without applying definitions to programs or algorithms.
- Writing only a conclusion and the major leaps in a proof, without showing quantifier instantiation or the conditions for applying a definition.
- Assuming that drawing a graph completes the proof and omitting the return to formal definitions.
- Confusing implication with equivalence, or negating quantified statements incorrectly.
- Doing only combinatorial counting exercises while skipping logic, relations, and proof training.

## AI-Era Perspective

Generative tools can suggest proof strategies, but they can also invent plausible-looking reasoning. Discrete mathematics is valuable because it supplies tools for reviewing such output: checking quantifiers, definitions, counterexamples, and inductive structure. In AI-assisted programming, these skills also support preconditions, invariants, type constraints, and test design.

## Official Resources

- [Current Stanford CS103 course homepage](https://web.stanford.edu/class/cs103/): Logic, proofs, sets, functions, graphs, and induction materials
- [Official archived CS103 supplement on relations](https://web.stanford.edu/class/archive/cs/cs103/cs103.1208/handouts/overview.html): The archive lists Binary Relations I / II; partial orders are not listed separately and are treated as an extension in this route

## Next Steps

- Efficient data organization: [CS61B Data Structures](../data-structures-and-algorithms/CS61B-Data-Structures.md)
- Formal models of computation and their limits: [Computability Theory](../computational-theory/computational-theory.md)
- Probability and uncertainty: [Probability and Mathematical Statistics](probability-and-statistics.md)
