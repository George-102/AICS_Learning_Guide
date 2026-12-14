# Database Systems: From Data Models to Query Execution and Transactions

A CMU 15-445 path for understanding how databases store, index, optimize, and execute queries reliably.

## Core Questions

Database systems study how to manage data efficiently, concurrently, and safely on persistent storage. Central questions include how data models express constraints, how queries move from a declarative language to an execution plan, why indexes accelerate access, and how correctness is preserved when transactions run concurrently.

## Prerequisites

- C++ programming, including data structures, complexity, memory management, building, and testing; BusTuB projects require C++
- Files, memory, operating systems, and cache fundamentals
- Basic SQL, including tables, joins, grouping, and aggregation
- Relations, logic, and proof foundations from discrete mathematics

## Learning Sequence

| Order | Course | Focus | Suggested effort |
| --- | --- | --- | --- |
| 1 | [CMU 15-445 Database Systems](../database-systems/CMU15-445-Database-Systems.md) | Storage, indexing, execution, and concurrency control | 100–160 hours |
| 2 | BusTuB projects | Implementing database mechanisms in code | Progress with the course projects |
| 3 | Data-intensive applications | Connecting databases to real services | 20–40 hours |

Understand the relational model and query semantics before moving into storage and execution. Do not study SQL syntax alone: writing a query does not explain why it is slow or how to design correct transaction boundaries. The value of a database course is that it connects requirements, data representation, algorithms, and concurrency guarantees.

## Course Positioning

CMU 15-445 uses the BusTuB teaching database as its practical vehicle and covers the relational model, SQL, storage, indexing, query execution, optimization, concurrency control, logging, and recovery. Learners read system code and implement core modules, bringing the work closer to systems development than simply using a database.

The path suits developers interested in backend infrastructure, data platforms, or high-performance applications. It does not require prior database-administration experience or cover every production database feature. Afterward, you should be able to explain the main path from parsing a query to returning its results and identify risks in transaction design.

## Key Skills

- Explain SQL semantics using relational algebra and execution operators
- Design schemas, constraints, and indexes while accounting for write costs
- Compare the costs of sequential scans, index scans, hash joins, and sort joins
- Explain the relationships among buffer pools, page organization, and disk I/O
- Design transaction isolation schemes and identify lost updates, nonrepeatable reads, and phantoms
- Understand the basics of logging, checkpoints, rollback, and crash recovery
- Test optimization hypotheses with execution plans and repeatable experiments

## Deliverable

Complete a small database feature or analysis project. On the systems track, implement an index, execution operator, or concurrency-control experiment in BusTuB. On the applications track, design a multi-table business system and submit a transaction and performance analysis.

Include the data model, key SQL, index rationale, transaction boundaries, test data, and execution plans. For concurrency work, state the isolation level and contention scenarios. For performance work, fix the data size and compare before and after results. Do not show only functional screenshots; explain the design trade-offs.

## Common Pitfalls

- Writing SQL without understanding execution plans, index selection, or statistics
- Indexing every column while ignoring write, space, and maintenance costs
- Treating a transaction as a block of code without specifying isolation and contention
- Testing only the single-threaded normal path and missing rollback, duplicate requests, and crash recovery
- Applying performance advice without testing it on your own data and workload

## AI-Era Perspective

AI can generate SQL, schemas, and optimization suggestions, but the results may violate constraints, introduce inefficient joins, or break transaction boundaries. Database training enables learners to review execution plans, design tests, and explain consistency guarantees. As AI applications add vector search and hybrid data, understanding traditional storage and transaction mechanisms remains fundamental to judging system capabilities and limits.

## Official Resources

- [CMU 15-445 Fall 2025 archived course homepage](https://15445.courses.cs.cmu.edu/fall2025/)
- [BusTuB project repository](https://github.com/cmu-db/bustub)
