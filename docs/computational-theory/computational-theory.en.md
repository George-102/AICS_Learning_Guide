# Computability Theory: Which Problems Algorithms Can Solve and at What Cost

A CS103-based study of automata, Turing machines, decidability, reductions, and computational complexity.

## Course Overview

- **Source:** Stanford University, CS103 Mathematical Foundations of Computing; official archived handouts supplement the coverage of pushdown automata
- **Prerequisites:** Propositional logic, quantifiers, sets, functions, induction, and basic graph theory
- **Programming language:** No large implementation project is required; Python can be used to construct simple automata
- **Language of instruction:** English materials
- **Difficulty:** Advanced
- **Estimated effort:** 80–120 hours according to this guide, including proofs and problem-classification exercises
- **Format:** Formal definitions, proofs, model construction, and counterexamples

## Course Positioning

Computability theory studies the power and limits of computation itself. It asks not only how to make a program faster, but whether an algorithm exists, whether different problems reduce to one another, and why some problems appear to require exponential search. Automata, Turing machines, decidability, and complexity classes together provide a precise language for discussing computation.

This page and [Discrete Mathematics](../mathematics/discrete-mathematics.md) use the same primary resource with different emphases. The discrete mathematics path develops general tools in logic, sets, proofs, relations, and graphs; this page applies them to formal languages, models of computation, the halting problem, and P and NP. If your proof foundations are weak, complete the discrete mathematics prerequisites rather than starting with complexity definitions.

The current CS103 materials cover context-free grammars; archived official handouts supplement the pushdown automata material. Independent learners should prioritize understanding which question each model answers, why models are equivalent, and which assumptions a proof uses. Memorizing definitions of P and NP and the conclusions of standard problems does not develop the ability to classify new problems.

## Learning Objectives

After completing the course, you should be able to:

- Define deterministic and nondeterministic finite automata and prove whether a language is regular.
- Explain the relationship between context-free grammars and pushdown automata.
- Describe Turing machines formally and use them to represent computable functions.
- Prove problems undecidable through diagonalization or reductions.
- Compare problem difficulty using polynomial-time reductions.
- Distinguish P, NP, NP-completeness, and undecidability.
- Write clear models, assumptions, and proof structures for computational problems.

## Core Topics

| Topic | Central question | Key tools |
| --- | --- | --- |
| Finite automata | Which patterns require only finite memory? | State diagrams, subset construction, pumping lemma |
| Formal languages | How can nested structures be described? | Current grammar materials and archived PDA handouts |
| Turing machines | What is universal computation? | Tapes, transition tables, encodings |
| Computability | Which problems have no algorithm? | Diagonalization, reductions |
| Complexity | How many resources does solving a problem require? | Time classes, verification, reductions |
| NP-completeness | Which problems share computational difficulty? | Polynomial reductions, standard problems |

## Learning Recommendations

1. **Identify what each model represents first.** Automata recognize languages, Turing machines model computation, and complexity classes describe resource growth; do not mix these concepts.
2. **Construct small machines yourself.** Draw a DFA for a simple language and convert it to an NFA; use the archived official PDA handouts to construct pushdown automata and verify the input-acceptance process.
3. **State the input encoding in undecidability proofs.** Many errors arise from failing to specify how a program or problem is encoded.
4. **State the direction of a reduction first.** Specify which known problem is reduced to the target problem and why that establishes hardness.
5. **Keep definitions and counterexamples for each complexity class.** In particular, distinguish NP from nondeterminism and undecidability from computational difficulty.
6. **Use a proof checklist.** Check the definitions, arbitrary choices, correctness of the construction, resource bounds, and conclusion one by one.

## Deliverable

Write a computational problem classification report. Choose a concrete problem and give its formal definition, input encoding, computational model, and resource measure, then use a construction or reduction to establish decidability or a complexity lower bound.

Include one rigorous proof and one failed attempt. The failed attempt may explain why an obvious construction is insufficient or why a theorem cannot be applied directly. If you discuss P and NP, limit yourself to established results and open boundaries; never present an unproven conjecture as a theorem. Readers should be able to verify each inference step.

## Common Pitfalls

- Conflating undecidability, NP-completeness, and merely running slowly.
- Memorizing standard theorems without being able to explain Turing-machine encodings or reduction direction.
- Applying the pumping lemma without correctly handling closure properties of regular languages.
- Understanding nondeterminism as a randomized algorithm rather than the existence of an accepting computation path.
- Generalizing from finite tests to all inputs without the universality required by a proof.

## AI-Era Perspective

AI can search for programs, suggest proofs, and assist with classification, but producing one example is not the same as solving every instance. Computability theory trains learners to distinguish verifiable evidence from general proofs, recognize unsolvable problems, and design approximations or restricted settings. It also clarifies the boundaries of automated solving, program verification, and computational resource limits.

## Official Resources

- [Current Stanford CS103 course homepage](https://web.stanford.edu/class/cs103/): Formal languages, Turing machines, decidability, and complexity materials
- [Official archived CS103 pushdown automata handout](https://web.stanford.edu/class/archive/cs/cs103/cs103.1132/lectures/17/Small17.pdf): An archived PDF supplementing PDA material omitted from the current resources

## Next Steps

- [Discrete Mathematics](../mathematics/discrete-mathematics.md)
- [CS61B Data Structures](../data-structures-and-algorithms/CS61B-Data-Structures.md)
- [Compiler Principles and Programming Languages](../compilers-and-programming-languages/PKU-Minic-Compiler-Practice.md)
