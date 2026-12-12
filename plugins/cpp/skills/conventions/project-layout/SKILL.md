---
name: project-layout
description: Use when creating a C++ project, adding a library or executable target, adding, placing or reviewing a header or source file, or placing third-party code.
---

# C++ project layout

Owns where library, application and test code lives and how public headers are placed. [Toolchain](../toolchain/SKILL.md) owns how CMake models the targets, and [naming](../naming/SKILL.md) owns namespaces.

## Default layout

Lay out a one-product repository like this for every compiler, and keep the shape as it grows.

```text
CMakeLists.txt, CMakePresets.json   the one build entry point
libs/<name>/include/<name>/         public headers of library <name>
libs/<name>/src/                    its implementation
app/src/                            the thin executable
tests/<name>/                       Catch2 cases for <name>, mirroring libs/<name>
```

- Add every `libs/*`, `app` and `tests` directory from the root `CMakeLists.txt` with `add_subdirectory`; build none on its own.
- Keep `app/` to linking libraries, the command line and the entry point; put reusable logic in libraries.
- Keep a single library with no app at the root (`include/<name>/`, `src/`, `tests/`, root `CMakeLists.txt`), and move it to `libs/<name>/` when a second library or an app arrives.

## Public headers

- Keep an owner prefix under each public include root even when it is the only child, `include/<library>/...`, so consumers write `<device/protocol/identity.hpp>`. Private headers beside implementation files need no prefix.
- Add a further folder such as `protocol/` only when it names a real contract or subsystem; a directory needs no matching namespace.
- Name a header and its source for the concept they own, `identity.hpp` and `identity.cpp`, and keep a type's declarations and out-of-line members together in that concept's module.

## Third-party code

Keep third-party source in a package cache, a `FetchContent` build directory, or `third_party/` when vendored on purpose, outside the product's public include root. Link its targets so they bring their own include paths and requirements, and write `#include` paths relative to the include roots.

## Products and models

- Keep meaningful product or ownership roots such as `client/`, `driver/` and `shared/`, each with its own `app/`, `libs/` and `tests/` as needed. Move code to `shared/` only when several products use it. Each product's `CMakeLists.txt` owns its local targets; a repository-level build may coordinate them.
- Organize by owning feature and responsibility. Add a `domain` folder or library only when a distinct model needs that boundary. Express a module boundary with public headers and target dependencies; folder depth and namespace depth are independent.

## Adding code

- Put new logic in the product and module that own the responsibility. Add `libs/<name>/` when it makes a cohesive API, controls dependencies, allows independent tests or serves several consumers; one consumer is enough when the boundary is useful. Create the directory with its first code.
- Give a new library a matching `tests/<name>/` in the same product, registered as its own target in that product's `tests/CMakeLists.txt`.
- Apply this layout to new work; keep an existing project's layout unless the task needs an architectural change.

## Check

Check that new code sits in the product and library that own it, a new library has its `tests/` directory and an owner prefix under its include root, no third-party tree sits under a public include root, and an existing repository keeps its shape.
