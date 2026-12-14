# CS61B Data Structures: Building Algorithmic and Data-Structure Intuition with Java

A Berkeley CS61B course that treats abstract data structures, complexity analysis, and engineering implementation as one integrated skill set.

## Course Overview

- **Source:** UC Berkeley, CS61B Data Structures, Fall 2026
- **Prerequisites:** Functions, conditionals, loops, arrays, and basic recursion; an introductory programming course is recommended
- **Programming language:** Java
- **Language of instruction:** English lectures and project instructions
- **Difficulty:** Intermediate to advanced
- **Estimated effort:** 120–180 hours according to this guide, including labs and projects
- **Materials:** Course website, handouts, discussion materials, and project skeletons

## Course Positioning

Writing programs and designing efficient programs are different skills. CS61B focuses on choosing data representations, organizing algorithms, analyzing complexity, and maintaining clear interfaces in real code. It is not a comprehensive introduction to Java syntax; it uses Java to implement and compare dynamic arrays, linked lists, trees, hash tables, graphs, and sorting algorithms.

The course's value lies in reconnecting data structures with algorithms. Different structures change the costs of querying, inserting, deleting, and traversing the same problem; different implementations of the same structure also impose different correctness and performance boundaries. Memorizing a table of Big-O bounds does not solve the practical design problems in the course projects.

CS61B projects generally require independent implementation of the core logic and extensive handling of edge cases. Independent learners should reserve time for debugging rather than treating reference code as a substitute for understanding. After the course, you can move to a more proof-oriented algorithms course or go directly into operating systems, databases, and compilers, applying the data-organization skills developed here.

## Learning Objectives

After completing the course, you should be able to:

- Choose arrays, linked lists, trees, hash tables, or graphs based on requirements.
- Explain the difference between an abstract data type and a concrete implementation, and keep interfaces stable.
- Analyze the time and space complexity of recursion, iteration, sorting, and searching.
- Implement binary search trees, balanced trees, hash tables, and basic graph algorithms.
- Handle empty structures, duplicate elements, extreme sizes, and invalid inputs.
- Verify implementations with tests, debugging, and simple benchmarks.
- Write concise reasons for design decisions rather than reporting only runtime results.

## Core Modules

| Module | Focus | Suggested deliverable |
| --- | --- | --- |
| Java and object-oriented programming | Classes, interfaces, inheritance, generics, exceptions | Clear interfaces and basic tests |
| Complexity and sorting | Asymptotic analysis, recursion, heaps, merge sort | Algorithm comparison report |
| Linear structures | Dynamic arrays, linked lists, queues, stacks | Generic container implementation |
| Trees and priority queues | Binary search trees, balancing, heaps | Ordered set and scheduler |
| Hash tables | Hashing, collision handling, load, resizing | Growable map |
| Graphs | Representation, traversal, shortest paths | Path-query tool |

## Learning Recommendations

1. **Learn only the Java you need first.** Focus on classes, interfaces, generics, exceptions, and simple collections; do not try to master the entire Java ecosystem before starting.
2. **Write down an invariant for every structure you implement.** State what must be true at any moment, then test it.
3. **Maintain a complexity table together with the reasoning.** Record not only the complexity but also which operation creates the cost and where the space goes.
4. **Write small tests before running the project.** Cover empty inputs, single elements, duplicates, and increasing or decreasing boundary orders.
5. **Keep failed experiments.** Compare naive and optimized implementations, recording data sizes and the execution environment.
6. **Reread your own design at the end.** Remove duplicated logic, review names and interfaces, and make sure someone else can use the structure through its public methods.

## Deliverable

Build a general-purpose graph path tool with unit tests. It should accept nodes, edges, and start and goal nodes, store directed or undirected graphs in adjacency lists, and use breadth-first search to find a path with the fewest edges.

Include a complexity explanation, at least ten edge-case and randomized tests, one example that rejects invalid input, and a runnable demonstration on a small network. You may add Dijkstra's shortest-path algorithm, but first ensure that basic search is correct. The project must compile and run in a clean environment, and its README should contain only the necessary build and usage instructions.

## Common Pitfalls

- Knowing how to call Java collections without understanding their internal structure or complexity conditions.
- Treating hash tables, trees, and graphs as isolated facts instead of choosing a structure by operation pattern.
- Ignoring engineering details such as resizing, deletion markers, and recursion depth.
- Testing only normal inputs and missing duplicates, empty graphs, and disconnected nodes.
- Claiming that one runtime measurement proves an algorithm superior without controlling data size and environment.

## AI-Era Perspective

AI can quickly generate data structures and unit tests, but it can also produce code with correct asymptotics and incorrect boundary behavior. CS61B-style training emphasizes review skills: state invariants, construct counterexamples, explain complexity, and verify results. As code generation becomes cheaper, judging whether a solution fits the problem matters more than memorizing an implementation.

## Official Resources

- [CS61B Fall 2026 course homepage](https://sp26.datastructur.es/)
- [Hello Algorithm visual guide](https://www.hello-algo.com/): A Chinese visual supplement for data structures and algorithms, not a replacement for course projects

## Next Steps

- Understand hardware and system layers: [Nand2Tetris](../digital-logic-and-computer-organization/Nand2Tetris.md)
- Organize instructions, memory, and I/O: [CS61C Computer Organization](../digital-logic-and-computer-organization/CS61C-Computer-Organization.md)
- Manage program and hardware resources: [MIT 6.1810 Operating System Engineering](../operating-systems/MIT6.1810-Operating-System-Engineering.md)
