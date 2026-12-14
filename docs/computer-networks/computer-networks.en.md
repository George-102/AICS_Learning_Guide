# Computer Networks: How Protocols Deliver Data across Unreliable Links

A Stanford CS144 path from links and IP to TCP and application protocols, building a testable and diagnosable model of networking.

## Core Questions

Computer networking studies how information travels from sender to receiver across multiple heterogeneous networks. Central questions include how to address and route traffic, how unreliable links provide a reliable byte stream, how applications share resources, and how network behavior can be observed and verified.

## Prerequisites

- Ability to program in C++ and understand bytes, encodings, classes, references, and memory management; CS144 labs require C++
- If you currently know only Python, complete a C++ bridge first: rewrite a small byte parser in C++ and work through the build and test workflow required by the course
- Processes, concurrency, and system calls from operating systems
- Basic data structures and complexity analysis
- Willingness to read English protocol documentation and use packet-capture tools

## Learning Sequence

| Order | Course | Focus | Suggested effort |
| --- | --- | --- | --- |
| 1 | [Stanford CS144](../computer-networks/Stanford-CS144.md) | End-to-end protocols and internet architecture | 100–150 hours |
| 2 | This page's diagnostic practice | Explaining real network behavior with evidence | 20–30 hours |
| 3 | [Database Systems](../database-systems/database-systems.md) | Data services built above the network | 80–140 hours |

Understand layering and protocol state machines first, then implement a simplified TCP or IP experiment. Do not reduce the course to memorizing the five-layer model: the transferable knowledge is what problem each layer solves, which guarantees it depends on, and how it behaves when it fails.

## Course Positioning

CS144 centers on internet protocols and networking experiments, covering the link layer, IP, routing, TCP, UDP, and application protocols while emphasizing implementation and observation of network behavior. Compared with merely calling a high-level HTTP client, this path explains connection establishment, retransmission, congestion control, and packet forwarding.

The course complements operating systems. An operating system manages resources on one machine; networking organizes multiple unreliable endpoints into a communication system. Both require state machines, concurrency, and failure paths, but networking adds latency, packet loss, and distributed timing, making testing and debugging harder.

The course does not automatically confer production network-operations expertise. Labs use controlled environments, while real networks add security, carrier policies, and complex infrastructure. Your results should demonstrate protocol understanding, implementation, and evidence-based diagnosis.

## Key Skills

- Explain encapsulation, demultiplexing, addressing, routing, and the end-to-end principle
- Trace TCP connection establishment, sequence numbers, acknowledgments, retransmission, and teardown
- Distinguish reliable delivery, flow control, and congestion control
- Write a simple client and server with sockets, handling timeouts and errors
- Use packet captures or logs to explain the protocol interactions in one request
- Design network-failure experiments and explain the effects of loss, duplication, reordering, and delay

## Deliverable

Build a reliable message transport project. Use C++ to implement a simplified UDP-based reliable protocol with sequence numbers, acknowledgments, timeout retransmission, and basic duplicate handling, then test it under simulated loss and reordering.

Include a protocol state diagram, message format, test scripts, and a set of fault-injection results. You may add a simple application-layer request, but do not rely on existing TCP to implement the core mechanism for you. For verification, vary the loss rate and record throughput and delivery results, explaining the design trade-offs.

## Common Pitfalls

- Memorizing protocol layers without describing the actual interactions in a request
- Understanding TCP reliability as never losing data while ignoring connection failures and application timeouts
- Confusing flow control with congestion control or attributing all low throughput to bandwidth
- Implementing only normal paths and missing duplicates, reordering, timeouts, and connection closure
- Taking packet-capture screenshots without analysis or mapping observations to protocol fields and states

## AI-Era Perspective

AI applications often enter through APIs and streaming responses, but network latency, connection reuse, timeouts, and retries directly affect experience and cost. Understanding protocol state machines helps in designing reliable clients, diagnosing performance problems, and reviewing AI-generated networking code. Networking is also a shared foundation for distributed systems and model-service deployment.

## Official Resources

- [Stanford CS144 course homepage](https://cs144.github.io/): The current term's notes, labs, and project schedule
