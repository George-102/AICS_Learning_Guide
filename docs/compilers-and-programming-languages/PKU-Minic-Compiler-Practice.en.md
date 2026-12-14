# PKU MiniC Compiler Practice: From Syntax Analysis to Target Code Generation

A Peking University MiniC course for building a runnable, testable compiler for a small C-like language.

## Course Overview

- **Source:** Peking University, MiniC compiler practice course
- **Prerequisites:** C, data structures, discrete mathematics, computer organization, and assembly fundamentals
- **Implementation language:** Determined by the course lab environment; fluency in reading C and assembly is recommended
- **Target language:** A C-like subset called MiniC
- **Language of instruction:** Chinese course materials
- **Difficulty:** Advanced
- **Estimated effort:** 100–160 hours according to this guide, including lab debugging
- **Format:** Staged labs, frontend/backend integration, and testing

## Course Positioning

MiniC practice divides compiler construction into engineering tasks that can be verified stage by stage. Beginning with lexical, syntactic, and semantic analysis, you progressively build an intermediate representation, implement control flow, functions, arrays, and other language features, and finally generate executable code. The emphasis is not on writing a complete compiler at once, but on giving every stage clear inputs, outputs, and error locations.

The path suits learners who already know programming and computer organization and want to understand language implementation. Compared with reading only the Dragon Book or Tiger Book, the projects force you to handle grammar conflicts, symbol tables, type checking, register allocation, and runtime conventions. The teaching language is limited in scope and should not be equated with an industrial compiler.

The labs have strong dependencies. A poor syntax-tree or IR interface early on will cause repeated rework during code generation. Define stable interfaces and test cases first, then extend the language incrementally rather than changing several stages simultaneously.

## Learning Objectives

After completing the course, you should be able to:

- Implement lexical analysis and report syntax errors with accurate locations
- Parse MiniC programs using grammars, syntax trees, and semantic actions
- Design symbol tables and type checking, handling scopes and invalid types
- Choose and implement an intermediate representation for expressions and control flow
- Build basic blocks, control-flow graphs, and simple optimizations
- Generate assembly or target code according to a calling convention
- Construct frontend and backend tests and identify the stage where an error originates

## Core Stages

| Stage | Main task | Acceptance focus |
| --- | --- | --- |
| 1 | Lexical and syntax analysis | Token streams, syntax trees, error recovery |
| 2 | Semantic analysis | Symbol tables, scopes, types, and declarations |
| 3 | Intermediate representation | Expressions, statements, functions, and control flow |
| 4 | Optimization and code generation | Basic blocks, registers, assembly conventions |
| 5 | Runtime and integration testing | Parameters, arrays, function calls, and boundaries |

Follow the selected term's official documentation for the exact lab divisions and target platform. Do not substitute language features and then skip the required course interfaces.

## Learning Recommendations

1. **Build a minimal end-to-end compiler first.** Take one simple expression all the way from source code to a running result.
2. **Fix the stage interfaces.** Specify the fields and ownership of tokens, syntax trees, symbol tables, and IR to reduce later rework.
3. **Build a test suite for errors.** Verify syntax errors, undeclared variables, type errors, and runtime boundaries separately.
4. **Limit each new feature.** Add only one of integers, branches, loops, or functions at a time, then run regression tests.
5. **Read generated code instead of checking only exit codes.** Confirm that calling conventions, stack frames, and return values match the target platform.
6. **Trace stages with debug output.** Make lexical, syntax, and IR output available rather than guessing from the final failure.

## Deliverable

Build a compiler that compiles and runs a MiniC subset. The minimum result should support variables, arithmetic and relational expressions, conditionals, loops, input/output, and basic function calls, with clear error messages.

Submit source code, build instructions, the supported language scope, a test-program collection, and at least three failing examples. Integration tests should cover nested control flow, function parameters, local variables, and boundary arithmetic. Finish by tracing one small program from source through syntax tree and IR to target code, and explain the key design decisions.

## Common Pitfalls

- Pursuing a large feature count without stable syntax-tree and IR interfaces
- Testing only correct programs and ignoring error location and subsequent recovery
- Leaving symbol scope, type rules, and calling conventions until code generation
- Copying lab code without being able to explain grammar conflicts or register choices
- Changing several stages at once, making regressions difficult to locate

## AI-Era Perspective

AI can help generate grammar rules, tree-walking code, and tests, but compilers require explicit contracts at every stage. MiniC practice trains developers to inspect intermediate representations, calling conventions, and error boundaries rather than only checking whether a program produced a result. These skills also transfer to static analysis, query planning, language servers, and code-transformation tools.

## Official Resources

- [PKU MiniC compiler practice documentation](https://pku-minic.github.io/online-doc/): Lab instructions, environment setup, project requirements, and reference materials

## Next Steps

- [Computability Theory](../computational-theory/computational-theory.md)
- [CS61C Computer Organization](../digital-logic-and-computer-organization/CS61C-Computer-Organization.md)
- [Modern Software Engineering](../software-engineering/modern-software-engineering.md)
