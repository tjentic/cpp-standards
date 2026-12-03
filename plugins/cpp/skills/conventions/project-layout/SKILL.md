---
name: project-layout
description: Use when creating a C++ project, adding a library or executable, placing a header or source file, or deciding where third-party code lives.
---

# C++ project layout

Owns where library, application and test code lives and how public headers are placed. [Toolchain](../toolchain/SKILL.md) owns how CMake models the targets, and [naming](../naming/SKILL.md) owns namespaces.

## Default layout

A one-product repository uses this layout for every compiler and keeps to it as it grows.

```text
CMakeLists.txt, CMakePresets.json   the one build entry point
libs/<name>/include/<name>/         public headers of library <name>
libs/<name>/src/                    its implementation
app/src/                            the thin executable
tests/<name>/                       Catch2 cases for <name>, mirroring libs/<name>
```

- The root `CMakeLists.txt` adds every `libs/*`, `app` and `tests` directory with `add_subdirectory`; none is built on its own.
- `app/` links libraries and owns the command line and entry point, and puts reusable logic in libraries.
- A repository that is one library with no app keeps `include/<name>/`, `src/`, `tests/` and the root `CMakeLists.txt` at the root, and moves the library to `libs/<name>/` when a second library or an app arrives.

## Public headers

- Keep an owner prefix under a public include root even when it is the only child: `include/<library>/...`, so consumers write `<device/protocol/identity.hpp>`. Private headers beside implementation files need no prefix.
- Add a further folder such as `protocol/` only when it names a real contract or subsystem. A directory doesn't require a namespace.
- Name a header and its source for the concept they own: `identity.hpp`, `identity.cpp`. Keep a type's declarations and out-of-line members together, in the module of the concept that owns them.

## Third-party code

Keep third-party source in a package cache, a `FetchContent` build directory, or `third_party/` when vendored on purpose, outside the product's public include root (invariant). Link its targets so they bring their own include paths and requirements, and write `#include` paths relative to the include roots.

## Products and models

- Keep meaningful product or ownership roots such as `client/`, `driver/` and `shared/`, with `app/`, `libs/` and `tests/` inside each as needed. Code moves to `shared/` only when several products use it. Each product's `CMakeLists.txt` owns its local targets, and a repository-level build may coordinate them.
- Organize by the owning feature and its responsibilities. Add a `domain` folder or library only when a distinct model needs that boundary. Express a module boundary with public headers and target dependencies; folder depth and namespace depth are independent.

## Adding code

- Put new logic in the product and module that own the responsibility. Add `libs/<name>/` when it makes a cohesive API, controls dependencies, allows independent tests or serves several consumers; one consumer is enough when the boundary is useful. Create a library directory when its first code arrives.
- Give a new library a matching `tests/<new-name>/` in the same product, registered as its own target in that product's `tests/CMakeLists.txt`.
- This layout is the default for new work. An existing project keeps its current layout unless the task needs an architectural change.

## Check

Check that new code sits in the product and library that own it, a new library has its `tests/` directory and an owner prefix under its include root, no third-party tree sits under a public include root, and an existing repository keeps its shape.
