# Development Toolchains of Programming Languages

## Descriptions

Although today's IDEs are powerful enough to package and run code with a single click, in some situations (for example, understanding how code is built, or pursuing maximum build efficiency) we still need to use the development toolchains of programming languages.

The differences between language toolchains come down to a few dimensions: **compilation/interpretation, build systems, package management, testing/formatting/linting, debugging and deployment, and the degree of toolchain unification**.

A quick comparison:

| Language              | Typical toolchain                                            | Characteristics                                      |
| --------------------- | ------------------------------------------------------------ | ---------------------------------------------------- |
| C/C++                 | gcc/clang/MSVC + Make/CMake/Bazel + vcpkg/Conan              | Compiled, fragmented build and dependency management, complex cross-platform configuration |
| Java                  | javac + Maven/Gradle + JUnit + JVM                           | Compiles to bytecode, unified JVM runtime, mature IDE and build ecosystem |
| C#/.NET               | `dotnet` CLI + MSBuild + NuGet + Roslyn                      | Unified official toolchain, highly integrated build, test, and package management |
| Python                | CPython/PyPy + pip/venv/poetry/conda + pytest/ruff           | Interpreted, many virtual environment and packaging tools, deployment often needs dependency isolation |
| JavaScript/TypeScript | Node + npm/pnpm/yarn + tsc/Vite/webpack + ESLint/Prettier + Jest/Vitest | The most complex front-end toolchain, many combinations of build, bundle, transpile, and lint |
| Go                    | `go build/test/fmt/mod`                                      | Highly unified official toolchain, simple dependencies and builds, often compiled into a single binary |
| Rust                  | `rustup` + `cargo` + crates.io + clippy/rustfmt              | Cargo unifies build, test, docs, and dependency management, an experience close to Go |
| Ruby/PHP              | RubyGems/Bundler, Composer                                   | Interpreted, strong framework ecosystem, package management and deployment follow framework conventions |

Everyone remembers their first hello world program: after editing `helloworld.c`, you compile it with `gcc` into an executable and then run it (if you do not understand that, search for *gcc compile* and understand the relevant material first). But what if your project consists of hundreds or thousands of C source files scattered across subdirectories? How do you compile and link them all together? And if one build of your project takes half an hour (quite common for large projects) and you only changed a semicolon, do you really have to wait another half hour?

That is where GNU Make shines: it lets you define the whole build process and the dependencies between each target file and source file in a script (the so-called `Makefile`), and recompile only the parts affected by your change, reducing build time.

CMake is a cross-platform automatic software build tool similar to GNU make, using `CMakeLists.txt` to define build rules; compared with make it offers more features and is widely used for all kinds of software builds. It is strongly recommended to learn GNU Make and become familiar with `Makefile` before learning CMake.

## Course Resources

- GNU Make: here is a [document](https://seisman.github.io/how-to-write-makefile/overview.html) that explains it in an accessible way.
- Besides the [official CMake Tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/index.html), the new-member training of the IPADS group at Shanghai Jiao Tong University also provides a [roughly one-hour video tutorial](https://www.bilibili.com/video/BV14h41187FZ).