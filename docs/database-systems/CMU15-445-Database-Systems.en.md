# CMU 15-445 Database Systems: From SQL Semantics to the Database Kernel

A CMU 15-445 and BusTuB path for implementing storage, indexing, query execution, concurrency control, and recovery mechanisms.

## Course Overview

- **Source:** Carnegie Mellon University, 15-445/645 Database Systems, archived Fall 2025 term
- **Prerequisites:** C++, data structures, operating systems, and relational database and SQL fundamentals
- **Programming language:** C++
- **Language of instruction:** English notes and project instructions
- **Difficulty:** Advanced
- **Estimated effort:** 100–160 hours according to this guide, including BusTuB projects
- **Practice format:** Code reading, module implementation, test execution, and performance analysis

## Course Positioning

15-445 does not teach fluent operation of one database; it explains why database systems are designed as they are. Starting from the relational model and SQL, it proceeds through disk storage, indexing, operator execution, and query optimization before turning to concurrency control, logging, and crash recovery. Every topic corresponds to concrete system mechanisms and engineering trade-offs.

BusTuB turns the concepts into code you can modify. Implementing a hash index or sort join requires handling page formats, buffers, memory lifetimes, exception paths, and test boundaries. Compared with calling a SQL API, this path gives a better account of why a database is slow or why a transaction fails.

The difficulty comes mainly from dependencies across layers. A query-execution problem may originate in type handling, page management, or memory management rather than in the algorithm itself. Independent learners should first run the baseline, understand the test framework, and then complete one module at a time while preserving evidence of every failure.

## Learning Objectives

After completing the course, you should be able to:

- Interpret SQL queries as relational algebra and operator trees
- Explain pages, tuples, table heaps, buffer pools, and disk I/O
- Implement and compare access structures such as B+ trees and hash indexes
- Execute queries using projection, join, aggregation, and sort operators
- Understand statistics, cardinality estimation, and query-plan selection
- Implement transaction scheduling, locking, or concurrency-control mechanisms
- Explain write-ahead logging, undo, checkpoints, and recovery procedures

## Core Modules

| Module | Key content | Practical check |
| --- | --- | --- |
| Relational model and SQL | Tables, constraints, relational algebra | Query semantics and counterexamples |
| Storage and indexing | Pages, table heaps, B+ trees | Correctness and I/O behavior |
| Query execution | Scans, joins, aggregation, sorting | Operator output and boundaries |
| Query optimization | Statistics, cardinality, plans | Execution-plan comparison |
| Concurrency control | Transactions, locks, isolation levels | Contention and deadlock tests |
| Logging and recovery | WAL, undo, redo, checkpoints | Fault injection |

## Learning Recommendations

1. **Develop C++ engineering skills first.** Master the build system, debugger, smart pointers, and test framework so that tool problems are not mistaken for database problems.
2. **Move from query semantics to physical plans.** For every exercise, specify inputs, outputs, filters, and data sizes.
3. **Handle index boundaries first.** Test empty trees, duplicate keys, page splits, deletion, and range queries separately.
4. **Explain optimizations through execution plans.** Compare join orders and index choices, and describe how statistics affect the outcome.
5. **Define the serial-equivalence goal before concurrency experiments.** Specify which execution histories are allowed, then design locks and tests.
6. **Draw a recovery timeline.** Put modifications, log writes, commits, crashes, and replay in order.

## Deliverable

Complete an independently verifiable database experiment in BusTuB, such as an index extension, query operator, or concurrency-control improvement. Submit a patch, design explanation, unit tests, and performance or fault-experiment results.

Cover the data structures, memory ownership, error handling, interfaces with existing modules, and known limitations. An index project should report results across different data distributions; a concurrency project should provide contention scenarios and lock ordering; a recovery project should specify the crash point. Reviewers should be able to run the tests on the course-designated baseline, not merely watch a feature demonstration.

## Common Pitfalls

- Implementing only ideal paths and missing empty inputs, duplicate keys, and resource failures
- Misunderstanding BusTuB's ownership and memory management, causing dangling references or leaks
- Equating SQL optimization with adding indexes without analyzing join order and statistics
- Confusing atomicity, durability, and isolation or designing transactions without explicit goals
- Adding locks arbitrarily to concurrent code without checking deadlocks and lock order
- Claiming a superior design from one performance run without fixing the data and environment

## AI-Era Perspective

Generative tools can produce SQL, tests, and system code, but database correctness depends on precise boundaries and failure models. 15-445-style training enables developers to inspect query plans, explain transaction contention, and design recovery tests. For AI applications, the same skills apply to metadata management, retrieval systems, and the data layer of high-concurrency inference services.

## Official Resources

- [CMU 15-445 Fall 2025 archived course homepage](https://15445.courses.cs.cmu.edu/fall2025/): The archived term used for this page's project and material mapping
- [BusTuB project repository](https://github.com/cmu-db/bustub)

## Next Steps

- [Computer Networks](../computer-networks/computer-networks.md)
- [Software Engineering](../software-engineering/modern-software-engineering.md)
- [Data Engineering Zoomcamp](https://github.com/DataTalksClub/data-engineering-zoomcamp): Moving from a single-machine database to data pipelines and platforms
