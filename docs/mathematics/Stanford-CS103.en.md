# Stanford CS103: Mathematical Foundations of Computing

## Course Overview

- **University:** Stanford University
- **Full course title:** CS103 *Mathematical Foundations of Computing*
- **Instructors:** Sean Szumlanski (lead instructor) and Keith Schwarz (course designer and former lead instructor)
- **Prerequisites:** Official CS103 requires CS106B / CS106X or equivalent programming background, either completed or concurrent. This guide's self-study adaptation requires only basic programming and recursion. Mathematically, only high-school algebra is required; trigonometry, complex numbers, calculus, and limits are not used
- **Programming language:** C++ for some exercises requiring programs written in Qt Creator
- **Difficulty:** 🌟🌟🌟🌟
- **Estimated effort:** About 120–150 hours over a 10-week term, with three 80-minute lectures and one recitation each week plus one problem set

CS103 is the first theory course in Stanford's computer science curriculum and, for many students, the place where they first genuinely learn to **write mathematical proofs**. It asks not how to write a program, but more fundamental questions: What are the limits of computation? Are there problems that no algorithm can solve even in principle? Why is sorting considered harder than searching? Its destination is one of the largest open problems in mathematics and computer science: **P = NP**.

The syllabus follows a rigorous, traditional progression in three stages. **Stage one is discrete mathematics and proof**, lectures 0–13: set theory; direct proof, contradiction, and contrapositive; propositional logic; first-order logic and quantifiers; functions including injections, surjections, and bijections; graph representations and traversal; the pigeonhole principle; and two-part mathematical induction. The central skill is not the facts themselves but the **standard of proof writing**. Dedicated handouts such as *Guide to Proofs*, *Proofwriting Checklist*, *Guide to Negation*, and *Guide to Logic Translations* separate learning how to think about a proof from learning how to write one. **Stage two is automata and formal languages**, lectures 14–20: deterministic and nondeterministic finite automata (DFA/NFA), the subset construction, regular expressions, the pumping lemma and Myhill-Nerode theorem for proving that languages are **not** regular, and context-free grammars (CFGs) and pushdown automata. This stage begins to model computation itself mathematically. **Stage three is computability and complexity theory**, lectures 21–27: Turing machines, decidability and undecidability through the halting problem, reducibility, and P, NP, and NP-completeness. The official description explicitly includes computability, complexity, and P = NP; the course does not stop after the first 20 lectures.

The course's most distinctive strength is its extreme emphasis on **proof writing**, which differs fundamentally from most Chinese discrete mathematics courses. Chinese courses based on textbooks such as Rosen's *Discrete Mathematics and Its Applications* generally emphasize concepts and calculations and often treat proofs briefly. CS103 instead teaches the craft of producing a logically rigorous, clearly structured proof without wasted words. Every problem set must be typeset as a PDF in LaTeX; **handwritten scans are not accepted**. Grading considers both intuition and execution: a correct conclusion is insufficient if any intermediate step is invalid, the notation is obscure, or the argument goes off topic. This training pays off when reading papers, proving algorithm properties, and justifying system designs later.

One warning in advance: the course is difficult because of its **cognitive load**, not its mathematical prerequisites. The facts stay within high-school mathematics, but switching from calculation to proof makes many students uncomfortable at first. With only one midterm and one final, plus 10 problem sets across the term, the pace is tight. The official *How to Succeed in CS103* addresses this adjustment directly and is strongly recommended before the course begins.

## Course Resources

- **Course website:** [https://web.stanford.edu/class/cs103/](https://web.stanford.edu/class/cs103/), the stable entry point, currently linked to the `cs103.1272` archive with the syllabus, handout index, problem sets, and recitation materials
- **Lecture videos:** Recordings are distributed through Canvas/Panopto and require a Stanford account. For independent learners, the **Lecture Slides and Condensed Lecture Slides PDFs on the lecture pages are publicly downloadable** and, together with the handouts, are sufficient for self-study
- **Core handouts**, all public and the most valuable free materials in the course:
  - [Mathematical Prerequisites](https://web.stanford.edu/class/cs103/prereqs): Confirms that only a few high-school skills are needed: polynomial multiplication, equation manipulation, exponents and logarithms, and elementary constructions
  - [Guide to Elements and Subsets](https://web.stanford.edu/class/cs103/elements_and_subsets): Sets, elements, subsets, and set-builder notation
  - [Guide to Proofs](https://web.stanford.edu/class/cs103/guide_to_proofs): Patterns for direct proofs, contradiction, contrapositive, existence, and universal statements
  - [Guide to Negation](https://web.stanford.edu/class/cs103/guide_to_negation): Mechanical rules for negating nested quantifiers, such as how to negate statements of the form for every x, there exists y
  - [Guide to Logic Translations](https://web.stanford.edu/class/cs103/guide_to_translation): Translating natural-language sentences into first-order logic formulas
  - [Guide to Proofs on Sets](https://web.stanford.edu/class/cs103/guide_to_proofs_on_sets) and [Guide to Proofs on Discrete Structures](https://web.stanford.edu/class/cs103/guide_to_proofs_on_discrete_structures): Templates for proving set equalities and statements about graphs and functions
  - [Guide to Induction](https://web.stanford.edu/class/cs103/guide_to_induction): Induction, including strong and structural induction
  - [Guide to the Subset Construction](https://web.stanford.edu/class/cs103/guide_to_the_subset_construction), [Guide to Regular Expressions](https://web.stanford.edu/class/cs103/guide_to_regexes), [Guide to State Elimination](https://web.stanford.edu/class/cs103/guide_to_state_elimination), [Guide to the Myhill-Nerode Theorem](https://web.stanford.edu/class/cs103/guide_to_myhill_nerode), and [Guide to CFGs](https://web.stanford.edu/class/cs103/guide_to_cfgs): Five focused handouts on automata and formal languages
  - Four **Checklists**, covering Proofwriting, Discrete Structures, Induction, and Logic Translation: Score each completed proof against them; they are the most valuable self-study companions
- **Textbook:** The course is based on its own handouts and does not require a specific textbook. Standard companion references are Kenneth H. Rosen, *Discrete Mathematics and Its Applications*, 8th edition, whose Chinese edition is 《离散数学及其应用》 (China Machine Press), and Michael Sipser, *Introduction to the Theory of Computation*, 3rd edition, whose Chinese edition is 《计算理论导引》. The latter's chapters correspond closely with the automata and computability material in the second half
- **Assignments:** Ten problem sets per term, released Friday afternoon and due the following Friday; the website's Problem Sets index links each set. PDFs are usually public, while solutions may require authorization
- **Exams:** [Midterm Exam Logistics](https://web.stanford.edu/class/cs103/exam_logistics), Midterm Practice Problems, and Midterm Solutions; the solutions page requires a Stanford account
- **Tools:** [Truth Table Tool](https://web.stanford.edu/class/cs103/tools/truth-table-tool/), an automatic truth-table generator for checking logical equivalences and quantifier negation, and [Overleaf](https://www.overleaf.com/), an online LaTeX editor for typesetting assignments
- **Archives:** Complete sites from previous terms are retained under versioned paths such as `/class/archive/cs/cs103/cs103.<term-number>/`, for example the recent `cs103.1272`, allowing independent learners to compare topic ordering across terms

## Lecture Outline

The table below follows the `cs103.1272` archive currently linked from the course entry point. It lists 28 lectures, numbered 0–27. The archive also notes that instructors may adjust the schedule, so the table explains topic order rather than promising permanent lecture numbers. Use the syllabus and handout index in the selected archive as the authoritative study sequence.

| Lecture | Topic | Core content |
| --- | --- | --- |
| 0 | Introduction and set theory | The course's main thread; definitions of sets, elements, brace notation, and elementary operations |
| 1 | Mathematical proofs | Direct proofs of conditionals; the assume / want-to-show structure |
| 2 | Indirect proofs | Contradiction, contrapositive, and uniqueness proofs |
| 3 | Propositional logic | Propositions, logical connectives, truth tables, logical equivalence, and implication |
| 4 | First-order logic, Part I | Predicates, quantifiers (∀ / ∃), and quantifier negation |
| 5 | First-order logic, Part II | Multiple quantifiers and translating natural language into first-order logic |
| 6 | Functions, Part I | Domains, ranges, injections, surjections, and bijections |
| 7 | Functions, Part II | Composition, inverse functions, and proofs of function properties |
| 8 | Set theory revisited | Power sets, Cartesian products, families of sets, and proofs of set equalities |
| 9 | Graphs, Part I | Graph definitions, degree, paths, and connectivity |
| 10 | Graphs, Part II | Trees, bipartite graphs, graph coloring, and Euler paths |
| 11 | Graphs, Part III, and the pigeonhole principle | The pigeonhole principle and its applications in graph theory |
| 12 | Mathematical induction, Part I | Ordinary induction: base case, inductive hypothesis, and inductive step |
| 13 | Mathematical induction, Part II | Strong induction, structural induction, and inductive fallacies |
| 14 | Finite automata, Part I | Formal DFA definitions, transitions, acceptance, and rejection |
| 15 | Finite automata, Part II | NFAs, nondeterminism, and ε-transitions |
| 16 | Finite automata, Part III | Subset construction: NFA → DFA; DFA minimization |
| 17 | Regular expressions | Syntax and semantics, equivalence with DFAs, and state elimination |
| 18 | Nonregular languages | Pumping lemma and Myhill-Nerode theorem: proving that a language is not regular |
| 19 | Context-free languages | Context-free grammars, derivation trees, pushdown automata, and ambiguity |
| 20 | Turing machines I | Formal definitions, tapes, states, and computation |
| 21 | Turing machines II | Encoding, universal computation, and computability intuitions |
| 22 | Turing machines III | Turing-recognizable languages, deciders, and closure properties |
| 23 | Unsolvable problems I | Reduction and diagonalization approaches to undecidability |
| 24 | Unsolvable problems II | The halting problem and the structure of reduction proofs |
| 25 | Complexity theory I | Time complexity classes and the definitions of P and NP |
| 26 | Complexity theory II | NP-completeness, reductions, and the P = NP question |
| 27 | Future directions | Follow-up topics in computability theory and a course summary |

## Learning Recommendations

1. **Read *Mathematical Prerequisites* and *How to Succeed in CS103* before starting.** The first shows that the mathematics never goes beyond high-school algebra and requires neither trigonometry nor calculus, which helps relieve anxiety about inadequate preparation. The second gives official advice on managing the pace.
2. **Treat the four checklists as mandatory acceptance criteria.** A common CS103 mistake is producing a proof that readers cannot follow. After each proof, work through the Proofwriting Checklist: Have you explicitly stated what to assume and what to show? Have you instantiated every quantifier correctly? Have you used undefined notation? This self-review is more effective than solving ten additional problems.
3. **Do not skip logic and quantifiers.** Lectures 3–5 may look like symbolic games, but later work on automata correctness, negated pumping-lemma statements, and formal definitions of complexity classes depends on expressing nested quantifiers such as for every ε, there exists N. Read the Guide to Negation three times.
4. **Draw state diagrams by hand in the automata section.** For every step of a DFA, NFA, or subset construction, a paper state diagram is faster than reading slides. Use the Truth Table Tool to check whether your logical translation preserves the original meaning.
5. **Use problem sets rather than exams to measure progress.** The public problem-set PDFs contain representative proof tasks for each lecture. Solutions often require a Stanford account, but you can check your proof structure with the checklist or compare it with standard proof patterns in the reference books.
6. **Account for differences when using Chinese textbooks.** Rosen covers sets, logic, graphs, induction, and combinatorics, but its automata and computability coverage is far less deep than CS103. Switch to Sipser's *Introduction to the Theory of Computation* for the second half and use the CS103 handouts on the subset construction, state elimination, and Myhill-Nerode theorem as concise guides to the corresponding Sipser chapters.

## References and Further Study

- [Official CS103 course homepage](https://web.stanford.edu/class/cs103/): The main entry point for the syllabus, lecture index, handouts, problem sets, and exam materials
- [Mathematical Prerequisites](https://web.stanford.edu/class/cs103/prereqs): The authoritative explanation of the mathematics required
- [Guide to Proofs](https://web.stanford.edu/class/cs103/guide_to_proofs): The course's central proof-writing tutorial, worth studying closely even outside the full course
- Kenneth H. Rosen, *Discrete Mathematics and Its Applications*, 8th edition, Chinese edition 《离散数学及其应用》 (China Machine Press): Covers sets, logic, graph theory, induction, and combinatorics, and is suitable as a Chinese-language companion for stage one
- Michael Sipser, *Introduction to the Theory of Computation*, 3rd edition, Chinese edition 《计算理论导引》: A standard text on automata, regular languages, computability, and complexity, closely aligned with the second half of CS103
- Sister courses: [Stanford CS154 Introduction to the Theory of Computation](https://web.stanford.edu/class/cs154/), which advances into computational complexity, and [Stanford CS161 Design and Analysis of Algorithms](https://web.stanford.edu/class/cs161/), which applies CS103's proof skills to algorithm analysis; these are the two most natural follow-up paths for theory
