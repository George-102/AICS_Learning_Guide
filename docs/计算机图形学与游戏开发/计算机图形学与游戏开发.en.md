# Computer Graphics and Game Development

Use GAMES101 to build foundations in rendering and geometry, then combine interaction, performance, and content into a playable prototype.

## Core Questions

This field studies how to turn three-dimensional scenes into images and how to let users interact with virtual worlds in real time. Core questions include how geometry is represented, how lighting and materials produce color, how cameras view scenes, how rendering meets performance budgets, and how gameplay systems remain understandable and debuggable.

Game development is one application of computer graphics, but the two are not identical. A playable prototype requires logic, interaction, audio, tools, and content skills, while deeper rendering engine work requires more mathematics and systems optimization.

## Prerequisites

- Proficiency with C++ or Python, including pointers, objects, and debugging tools.
- Foundations in linear algebra, geometry, calculus, and basic optics.
- Familiarity with computer architecture, operating systems, memory, and performance measurement.
- Basic algorithms, data structures, and object-oriented design skills.
- The ability to use Git, build tools, and graphics debuggers.

If your mathematical foundations are weak, fill in linear algebra and geometry first. Building a prototype with a high-level engine is a reasonable starting point, but it cannot replace an understanding of the rendering pipeline and performance bottlenecks.

## How This Specialization Fits

This is a specialization overview, not a repeat of the GAMES101 course. The main course builds graphics foundations, while the game development component uses small prototypes to develop interaction and systems integration experience.

This is an elective path for learners interested in rendering, engines, graphics tools, or game development. Choose your depth according to your goal: engine-focused work needs stronger graphics and systems skills, while gameplay-focused work needs stronger design, interaction, and teamwork skills.

## Main Course: GAMES101

[GAMES101: Introduction to Computer Graphics](https://sites.cs.ucsb.edu/~lingqi/teaching/games101.html) covers rasterization, geometry, materials, lighting, ray tracing, and animation. It helps learners understand how images are generated from both mathematical and implementation perspectives.

The course emphasizes offline or general graphics principles and does not fully cover how commercial game engines are architected. Follow the current official materials and implement concepts as small experiments rather than only viewing rendered results.

## Learning Priorities

- Geometry and transformations: vectors, matrices, coordinate spaces, and projection.
- Rasterization: clipping, depth testing, anti-aliasing, and visibility.
- Lighting and materials: local lighting, textures, and shading models.
- Ray tracing: intersection, recursion, sampling, and noise.
- Animation and performance: curves, skinning, time, and rendering budgets.

## Suggested Order of Action

1. Implement a minimal rasterizer first and verify transformations, projection, and depth.
2. Add lighting, textures, and shadows incrementally, retaining screenshots at each stage.
3. Learn a game engine and complete an interactive prototype with input and state systems.
4. Use a profiler to locate CPU, GPU, and memory bottlenecks.
5. Choose deeper study in rendering, physics, toolchains, or gameplay systems according to your goal.

## Concrete Project

Complete a playable small 3D prototype with movement, collision, interactive objects, a simple interface, and sound effects, and implement one graphics experiment such as shadows, textures, or simplified ray tracing.

Submit code, build instructions, design documentation, performance records, and a demo video. Acceptance requires a build from a clean environment, running on the target device, and an explanation of frame rate, memory, known issues, and controls.

## Perspective in the AI Era

AI can help generate shaders, scene code, art sketches, and debugging suggestions, but graphics problems usually need to be diagnosed using mathematics, visual results, and performance data together. Learners need to review generated code for correctness, licensing, and runtime cost.

Generative content tools will change asset production workflows, but they will not eliminate the importance of rendering, performance, and interaction design. People who can integrate art, gameplay, and real-time rendering will remain valuable.

## How to Tell Whether This Fits You

- You enjoy working with mathematics, visual results, and real-time performance at the same time.
- You are willing to implement principles from the ground up and still finish interactive work.
- You have patience for details such as coordinate conventions, depth, and flicker.
- You are willing to choose between engine development and gameplay development according to your goal.

## Common Pitfalls

- Only assembling scenes without understanding transformations, lighting, or the rendering pipeline.
- Focusing only on visuals while ignoring input, state, performance, and accessibility.
- Copying shaders without being able to diagnose problems when they occur.
- Using assets with unclear provenance or licensing.
- Expanding scenes without establishing a performance budget.

## Official Resources

- [GAMES101: Introduction to Computer Graphics](https://sites.cs.ucsb.edu/~lingqi/teaching/games101.html)
