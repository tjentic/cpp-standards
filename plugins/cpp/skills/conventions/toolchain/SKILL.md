---
name: toolchain
description: Use when creating, configuring, editing or reviewing a C++ project's CMakeLists.txt, CMakePresets.json, compiler, C++ standard, warnings, sanitizers, debugger, editor setup or build and test gate.
---

# C++ toolchain

Owns the compiler, C++ standard, debugger, and how CMake models targets, presets, warnings and sanitizers. [Project layout](../project-layout/SKILL.md) owns the folder tree, [testing](../testing/SKILL.md) the tests, and [dependency selection](../dependency-selection/SKILL.md) what a project depends on.

## Compiler and debugger

Build with g++ 16 or later and debug with gdb. Target a new project at C++23 with extensions off (`CMAKE_CXX_STANDARD 23`, `CMAKE_CXX_STANDARD_REQUIRED ON`, `CMAKE_CXX_EXTENSIONS OFF`), and C++20 only for a consumer that needs it. Require `cmake_minimum_required(VERSION 3.28)`, which covers version 6 presets. Compile the project to confirm the toolchain supports what it uses.

## Targets

- Model the project in CMake: reusable logic in library targets, thin executables. Get another component's sources, include paths and flags by linking its target, without compiling its sources or repeating its include paths and flags.
- Expose public headers with `target_include_directories`, and give a library other targets use a namespaced alias such as `project::core`.
- Set warnings, sanitizers, definitions, options, flags and include paths per target, never directory-wide or globally.
- List source files explicitly.

## Presets

- Keep configure, build and test presets in `CMakePresets.json`. Build out of source under `build/<preset>/`, export `compile_commands.json`, and keep build output out of Git.
- Give a new project three Ninja presets: `dev` (Debug with AddressSanitizer and UBSan), `release` (optimized) and `gdb` (Debug without sanitizers).

```text
cmake --preset dev
cmake --build --preset dev
ctest --preset dev --output-on-failure
```

## Warnings and sanitizers

- Link each target to a `<project>_warnings` interface library, with `-Werror` behind a CMake option that is off by default.
- Link each target to a `<project>_sanitize` interface library whose option the `dev` preset turns on. It needs the sanitizer flags as link options as well as compile options, or linking fails.

```cmake
add_library(my_tool_warnings INTERFACE)
target_compile_options(my_tool_warnings INTERFACE
    -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion)

add_library(my_tool_sanitize INTERFACE)
if(MY_TOOL_SANITIZE)
    target_compile_options(my_tool_sanitize INTERFACE
        -fsanitize=address,undefined -fno-omit-frame-pointer)
    target_link_options(my_tool_sanitize INTERFACE -fsanitize=address,undefined)
endif()
```

## Editors

Point clangd at the `dev` compile database with a `.clangd` file: `CompileFlags: { CompilationDatabase: build/dev }`.

## Check

Configure, build and test with the `dev` preset (and `gdb` when debugging), and check that every flag is on a target, sources are listed, and the C++ standard in `CMakeLists.txt` is the one the code needs.
