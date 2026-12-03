---
name: toolchain
description: Use when configuring or changing a C++ project's compiler, C++ standard, CMake targets, presets, warnings, sanitizers, debugger or editor setup, or the build and test gate.
---

# C++ toolchain

Owns the compiler, C++ standard, debugger, and how CMake models targets, presets, warnings and sanitizers. [Project layout](../project-layout/SKILL.md) owns the folder tree, [testing](../testing/SKILL.md) the tests, and [dependency selection](../dependency-selection/SKILL.md) what a project depends on.

## Compiler and debugger

Build with g++ (GCC) and debug with gdb. A new project targets C++23 with extensions off (`CMAKE_CXX_STANDARD 23`, `CMAKE_CXX_STANDARD_REQUIRED ON`, `CMAKE_CXX_EXTENSIONS OFF`); use C++20 only for a consumer that needs it. The minimum is g++ 16 and `cmake_minimum_required(VERSION 3.28)`, which covers version 6 presets. Compile the project to check the toolchain supports what it uses.

## Targets

- CMake is the project model. Reusable logic goes in library targets and executables stay thin. A consumer links a target to get another component's sources, include paths and flags, and never compiles another component's sources or repeats its include paths and flags.
- Expose public headers with `target_include_directories`, and give a library used by other targets a namespaced alias such as `project::core`.
- Apply warnings, sanitizers, definitions and options per target, with flags and include paths set only per target, never directory-wide or global.
- List source files explicitly, so a new file shows in review.

## Presets

- Keep configure, build and test presets in `CMakePresets.json`. Build out of source under `build/<preset>/`, export `compile_commands.json`, and keep build output out of Git.
- A new project has three Ninja presets: `dev` (Debug with AddressSanitizer and UBSan), `release` (optimized) and `gdb` (Debug without sanitizers, for clean stepping).

```text
cmake --preset dev
cmake --build --preset dev
ctest --preset dev --output-on-failure
```

## Warnings and sanitizers

- Each project has a `<project>_warnings` interface library with `-Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion`, linked to its targets, and `-Werror` as a CMake option off by default.
- Each project has a `<project>_sanitize` interface library that, when its option is on, adds `-fsanitize=address,undefined -fno-omit-frame-pointer` to `target_compile_options` and `-fsanitize=address,undefined` to `target_link_options`; linking fails without the latter. The `dev` preset turns the option on.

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

Configure, build and test with the `dev` preset, and with `gdb` when debugging. Check that every flag is on a target, sources are listed, and the C++ standard in `CMakeLists.txt` is the one the code needs.
