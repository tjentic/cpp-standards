---
name: toolchain
description: Use when configuring or changing a C++ project's compiler, C++ standard, CMake targets, presets, warnings, sanitizers, debugger or editor setup, or the build and test gate.
---

# C++ toolchain

Owns the compiler, the C++ standard, the debugger, and how CMake models targets, presets, warnings and sanitizers. [Project layout](../project-layout/SKILL.md) owns the folder tree, [testing](../testing/SKILL.md) owns the tests, and [dependency selection](../dependency-selection/SKILL.md) owns what a project depends on.

## Agreed

### Compiler and debugger

- Build with g++ (GCC) and debug with gdb. A new project targets C++23 with compiler extensions off (`CMAKE_CXX_STANDARD 23`, `CMAKE_CXX_STANDARD_REQUIRED ON`, `CMAKE_CXX_EXTENSIONS OFF`). Use C++20 only for a consumer that needs it. Compile the project to check the toolchain supports what it uses. The minimum is g++ 16, the version TJ Agents targeted, and CMake 3.28 (`cmake_minimum_required(VERSION 3.28)`, which also covers version 6 presets). The source gives no reason for extensions off. Source: [TJ Agents `gpp:toolchain`](https://github.com/tj-agents/cpp/blob/5b116c470c951760f668825814cef0a5df11d763/.agents/gpp/contract/toolchain/SKILL.md); [TJ Agents `cpp:build`](https://github.com/tj-agents/cpp/blob/5b116c470c951760f668825814cef0a5df11d763/.agents/base/contract/build/SKILL.md); [TJ Agents `gpp:scaffold`](https://github.com/tj-agents/cpp/blob/5b116c470c951760f668825814cef0a5df11d763/.agents/gpp/utility/scaffold/SKILL.md).

### Targets

- Use CMake as the project model. Put reusable logic in library targets and keep executable targets thin. A consumer links a target, and never compiles another component's source files or repeats its include paths and flags. The source gives no reason. Source: TJ Agents `cpp:build`.
- Expose public headers with `target_include_directories`, and give a library a namespaced alias such as `project::core` when other targets use it. Source: TJ Agents `cpp:build`.
- Apply warnings, sanitizers, definitions and options to targets. Don't use directory-wide flags or global include paths. The source gives no reason. Source: TJ Agents `cpp:build`.
- List source files explicitly, with no globbing. Why: a build change then shows in review when a source file is added, instead of a glob changing the target silently. Source: TJ Agents `cpp:build`.

### Presets

- Keep the configure, build and test presets in `CMakePresets.json`, so a fresh clone builds from named presets without remembering generator flags or build directories. Build out of source under `build/<preset>/`, export `compile_commands.json`, and never commit build output. Source: TJ Agents `cpp:build`.
- A new project has three presets, built with Ninja. `dev` is a Debug build with AddressSanitizer and UBSan. `release` is optimized. `gdb` is Debug without sanitizers, for clean stepping in gdb. Source: TJ Agents `gpp:scaffold`.

```text
cmake --preset dev
cmake --build --preset dev
ctest --preset dev --output-on-failure
```

### Warnings and sanitizers

- Give each project a `<project>_warnings` interface library with `-Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion`, and link it to the project's targets. Make `-Werror` a CMake option that is off by default. Source: [TJ Agents `gpp:scaffold` CMake template](https://github.com/tj-agents/cpp/blob/5b116c470c951760f668825814cef0a5df11d763/.agents/gpp/utility/scripts/templates/CMakeLists.txt.in).
- Give each project a `<project>_sanitize` interface library that adds `-fsanitize=address,undefined -fno-omit-frame-pointer` when its option is on, in `target_compile_options`, and `-fsanitize=address,undefined` in `target_link_options`. Linking fails without the link option. The `dev` preset turns the option on. Source: TJ Agents `gpp:scaffold` CMake template.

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

### Editors

- Point clangd at the `dev` compile database with a `.clangd` file containing `CompileFlags: { CompilationDatabase: build/dev }`, so the editor sees the flags the build uses. Source: [TJ Agents `.clangd` template](https://github.com/tj-agents/cpp/blob/5b116c470c951760f668825814cef0a5df11d763/.agents/gpp/utility/scripts/templates/.clangd.in).

## Check

For a toolchain or build change, configure, build and test with the `dev` preset, and with `gdb` when you debug. Check that every flag is on a target, that sources are listed, and that the C++ standard in `CMakeLists.txt` is the one the code needs.
