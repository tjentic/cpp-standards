---
name: project-layout
description: Use when creating a C++ project, adding a library or executable, placing a header or source file, or deciding where third-party code lives.
---

# C++ project layout

Owns where library, application and test code lives, how public headers are placed, and how the layout grows. [Toolchain](../toolchain/SKILL.md) owns how CMake models the targets in it, and [naming](../naming/SKILL.md) owns namespaces.

## Agreed

### The default layout

- A repository with one product uses this layout, and keeps to it as the project grows. It is the same for every compiler, because a portable CMake project builds the same under each. Source: [TJ Agents `cpp:structure`](https://github.com/tj-agents/cpp/blob/5b116c470c951760f668825814cef0a5df11d763/.agents/base/contract/structure/SKILL.md).

```text
CMakeLists.txt, CMakePresets.json   the one build entry point
libs/<name>/include/<name>/         public headers of library <name>
libs/<name>/src/                    its implementation
app/src/                            the thin executable
tests/<name>/                       Catch2 cases for <name>, mirroring libs/<name>
```

- The root `CMakeLists.txt` adds every `libs/*`, `app` and `tests` directory with `add_subdirectory`. None is built on its own. Source: TJ Agents `cpp:structure`.
- `app/` links libraries and owns the command line and the entry point. It holds no reusable logic. Why: logic in a library can be tested and reused. Source: TJ Agents `cpp:structure`.
- A repository that is one library with no app keeps it at the root: `include/<name>/`, `src/`, `tests/` and the root `CMakeLists.txt`. Move the first library to `libs/<name>/` when a second library or an app arrives. Source: TJ Agents `cpp:structure`.

### Public headers

- Keep an owner prefix under a public include root even when it is the root's only child: `include/<library>/...`, so consumers write `<device/protocol/identity.hpp>`. Private headers beside implementation files need no prefix. Why: compilers search several include roots, and storing a dependency elsewhere doesn't keep its header names apart from yours. Source: TJ Agents `cpp:structure`.
- Add a further folder such as `protocol/` only when it names a real contract or subsystem. A directory doesn't require a C++ namespace. Source: TJ Agents `cpp:structure`.
- Name a header and its source for the concept they own: `identity.hpp` and `identity.cpp`. Keep a type's declarations and its out-of-line member definitions together, and don't make a generic `validation` or `errors` module. Why: a reader finds a type's rules beside the type. Source: TJ Agents `cpp:structure`.

### Third-party code

- Keep a third-party library's own source and include trees in a package cache, in the build directory of a `FetchContent` download, or in `third_party/` when you vendor it on purpose. Never copy it under the product's public include root. Link its targets so they bring their own include paths and requirements, and never write a cache or build path in an `#include`. Why: copying it under your include root makes its headers look like yours. Source: TJ Agents `cpp:structure`.

### Products and models

- Keep meaningful product or ownership roots such as `client/`, `driver/` and `shared/` instead of flattening them, and apply `app/`, `libs/` and `tests/` inside each. Include only the directories a product needs. Code moves to `shared/` only when several products really use it. Each product's `CMakeLists.txt` owns its local targets, and a repository-level build may coordinate them. Why: the single-product layout is a rule of thumb, not a reason to flatten a repository with real boundaries. Source: TJ Agents `cpp:structure`.
- Organize by the owning feature and its responsibilities. Add a `domain` folder or library only when a distinct model needs that boundary, because a passive protocol record doesn't. Express a module boundary with public headers and target dependencies. Folder depth and namespace depth are independent. Source: TJ Agents `cpp:structure`.

### Adding code

- Put new logic in the product and module that own the responsibility. Add a library target under `libs/<name>/` when it makes a cohesive API, controls dependencies, allows independent tests or serves several consumers. One consumer is enough when the boundary is useful. Keep known growth in the design, and don't create empty library directories ahead of need. Source: TJ Agents `cpp:structure`.
- Give a new library a matching `tests/<new-name>/` directory in the same product, registered as its own target in that product's `tests/CMakeLists.txt`. Source: TJ Agents `cpp:structure`.
- This layout is the default for new work and not permission to reorganize an existing project in passing. Follow the repository's current layout unless the task needs an architectural change. Source: TJ Agents `cpp:structure`.

## Check

For new code, check that it sits in the product and library that own it, that a new library has its `tests/` directory and an owner prefix under its include root, and that no third-party tree sits under a public include root. For an existing repository, check the change leaves its established shape alone.
