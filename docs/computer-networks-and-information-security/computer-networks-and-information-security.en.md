# Computer Networking and Information Security

Use CS155 as the main thread for understanding protocols, cryptography, memory, and web security boundaries from an attacker's perspective.

## Core Questions

This field studies how information travels reliably over networks and how systems resist eavesdropping, tampering, forgery, and unauthorized access. Core questions include where trust comes from, why protocols can contain security vulnerabilities, what an attacker can control, and how defenses cover an entire system.

Security is not a feature added just before launch. It is a property that runs through requirements, architecture, implementation, deployment, and operations. Memorizing vulnerability names cannot replace analysis of threat models and boundaries.

## Prerequisites

- Foundations in data structures, algorithms, operating systems, and networking.
- Proficiency with C or Python, including an understanding of memory, processes, and system calls.
- Familiarity with TCP/IP, HTTP, DNS, TLS, and common networking devices.
- Basic probability, number theory, and cryptography concepts.
- The ability to debug programs in an isolated lab environment while following authorized testing rules.

If your networking protocol foundations are weak, take a computer networking course first. Security labs must be limited to systems you own or have explicit authorization to test.

## How This Specialization Fits

This is a specialization overview. The course focuses on computer security foundations and does not replace specialized training in cryptography, network security, or security engineering.

This is an elective path for learners interested in understanding software vulnerabilities, building secure systems, or conducting security research. Even if your goal is not a security role, threat modeling and boundary checking can improve everyday engineering quality.

## Main Course: Stanford CS155

[Stanford CS155: Computer and Network Security](https://cs155.stanford.edu/) covers software security, network security, web security, applied cryptography, and systems security. It pairs attack principles with defense mechanisms to help learners understand why secure design is necessary.

Course materials may change by semester, so use the current official page for practical work. Do not only reproduce attack steps; explain the root cause, scope of impact, remediation, and how to verify the fix afterward.

## Learning Priorities

1. Threat modeling: assets, attackers, entry points, trust boundaries, and attack surface.
2. Software security: memory corruption, integer issues, input handling, and code execution.
3. Network security: protocol flaws, eavesdropping, replay, denial of service, and boundary devices.
4. Web security: authentication, authorization, sessions, injection, and cross-site attacks.
5. Applied cryptography: hashes, symmetric encryption, public-key cryptography, and key management.
6. Security validation: fuzzing, static analysis, log auditing, and least privilege.

## Suggested Order of Action

1. Draw the target system's data flows and trust boundaries before choosing defenses.
2. Follow the course topics and, for each vulnerability, cover its root cause, exploitation conditions, and fix verification.
3. Practice in an isolated lab and never use real third-party services as attack targets.
4. Add regression tests and misuse-scenario tests after fixing the system.
5. Read a public security advisory and trace the full process from disclosure to remediation.

## Concrete Project

Choose an open-source or self-built teaching application and complete a scoped security audit. The project should include a threat model, an inventory of assets and entry points, one reproducible vulnerability, a remediation patch, and a verification report.

The report must state the authorized scope of the experiment, impact, root cause, fix, and residual risk. Acceptance depends not on the number of vulnerabilities but on whether the evidence is reliable, the fix addresses the root cause, and the system has regression tests.

## Perspective in the AI Era

AI can assist with code audits, generate attack tests, and explain security advisories, but its output can miss context or include false positives that cannot actually be exploited. Learners need to verify the evidence chain and judge whether a recommendation breaks functionality or introduces new risk.

As AI applications connect to more tools and data, prompt injection, data leakage, privilege escalation, and supply chain issues become more prominent. Security competence is therefore a prerequisite for moving model applications from demos to production.

## How to Tell Whether This Fits You

- You habitually ask about system trust boundaries and worst cases.
- You are willing to understand both attack principles and remediation engineering.
- You can experiment within authorized boundaries and record evidence precisely.
- You have patience for details and do not treat "nothing found" as proof of security.

## Common Pitfalls

- Equating security with hiding interfaces or using a particular security product.
- Testing unauthorized systems, or recording attack steps without documenting the fix.
- Ignoring authentication and authorization, key management, and supply chain risk.
- Fixing one symptom without addressing the root cause in similar code.
- Relying entirely on AI scan results without manually reviewing context.

## Official Resources

- [Stanford CS155: Computer and Network Security](https://cs155.stanford.edu/)
