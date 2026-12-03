---
name: naming
description: Use when naming or renaming a C++ type, concept, function, variable, member, constant or namespace.
---

# C++ naming

Owns how C++ identifiers, types and namespaces are named. [Code style](../code-style/SKILL.md) owns formatting, and [project layout](../project-layout/SKILL.md) owns file names.

## Identifiers

- Variables, functions and namespace components are `snake_case`. Types, classes and concepts are `PascalCase`.
- A private member variable ends in an underscore: `name_`, not `m_name`.
- A constant has no prefix: `constexpr auto notes_filename = "notes.txt"`, unlike `k_notes_filename`.

## Type names

- Name a type with the clearest noun for what it is, and let the namespace supply project and subsystem context. Add a category word (`Record`, `Data`, `Model`, `Info`, `Manager`, `Helper`) only when it tells the reader something the rest of the name doesn't.
- Add a qualifier only to separate representations or responsibilities that exist side by side at a boundary: `IdentityRequest` from `Identity`, `ContextConfig` from a context.
- Keep an established name whose qualifier carries that distinction. `winwrap::kernel::driver::Context` needs no repeated `driver`; `ObjectContext<T>` stays because it names a wrapper.
- Keep the clear domain noun (`Identity`, `IdentityRequest`) instead of a generic one chosen to shorten a qualified name.

```cpp
namespace device::protocol {
struct Identity { ... };         // not DeviceIdentityRecord: the namespace says "device"
struct IdentityRequest { ... };  // the qualifier separates it from Identity
}
```

## Namespaces

- Put reusable and shared code in a stable top-level snake_case namespace derived from the owning project or library. Add a nested namespace for a cohesive subsystem, a shared contract or a distinct set of responsibilities; a known boundary can be explicit from the start.
- A feature, a domain noun, a file, a build target or a folder doesn't get its own namespace. `device::protocol::Identity` sits in `protocol` because client and driver share that wire contract, and needs no `identity` namespace.
- Introduce a `domain` namespace when an explicit domain layer's types must be told apart from protocol, persistence or presentation representations.
- Qualify names at public and cross-namespace boundaries. An implementation file may use a narrow using-declaration or namespace alias.

## Operation names

- Name an operation with a verb for what it does (`query_identity`, `Identity::decode`, `IdentityRequest::validate`), without repeating the type's name.
- Name a fallible constructor `create`, or a more specific verb such as `parse`, `decode` or `open` when it describes the work better.
- Name a transformation that returns a changed copy for its meaning: `shifted_by`, `normalized`, `rescheduled`. Use `with_title` only for exactly a copy with the title replaced.

## Check

Check that a new or renamed type's namespace supplies the context and any category word adds meaning. Name the subsystem, contract or responsibility each new namespace stands for.
