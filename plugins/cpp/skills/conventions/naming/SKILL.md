---
name: naming
description: Use when naming, renaming or reviewing the name of any C++ type, concept, function, variable, member, constant or namespace, including while writing new code.
---

# C++ naming

Owns how C++ identifiers, types and namespaces are named. [Code style](../code-style/SKILL.md) owns formatting, and [project layout](../project-layout/SKILL.md) owns file names.

## Identifiers

- Write variables, functions and namespace components in `snake_case`, and types, classes and concepts in `PascalCase`.
- End a private member variable in an underscore: `name_`.
- Give a constant no prefix: `constexpr auto notes_filename = "notes.txt"`.

## Type names

- Name a type with the clearest noun for what it is, and let the namespace supply project and subsystem context. Add a category word (`Record`, `Data`, `Model`, `Info`, `Manager`, `Helper`) only when it tells the reader something the rest of the name doesn't.
- Add a qualifier only to separate representations or responsibilities that exist side by side at a boundary: `IdentityRequest` from `Identity`, `ContextConfig` from a context.
- Keep an established name whose qualifier carries such a distinction (`ObjectContext<T>` names a wrapper), and drop a qualifier the namespace repeats (`winwrap::kernel::driver::Context`).
- Keep the clear domain noun (`Identity`, `IdentityRequest`) over a generic one chosen to shorten a qualified name.

```cpp
namespace device::protocol {
struct Identity { ... };         // not DeviceIdentityRecord: the namespace says "device"
struct IdentityRequest { ... };  // the qualifier separates it from Identity
}
```

## Namespaces

- Put reusable and shared code in a stable top-level snake_case namespace derived from the owning project or library. Nest a namespace for a cohesive subsystem, a shared contract or a distinct set of responsibilities; a known boundary can be explicit from the start.
- Give a feature or domain noun a namespace only when it meets the criteria above, and mirror no file, build target or folder in the namespace tree. `device::protocol::Identity` sits in `protocol` because client and driver share that wire contract, with no `identity` namespace.
- Add a `domain` namespace when an explicit domain layer's types must be told apart from protocol, persistence or presentation representations.
- Qualify names at public and cross-namespace boundaries. An implementation file may use a narrow using-declaration or namespace alias.

## Operation names

- Name an operation with a verb for what it does, without repeating the type's name: `query_identity`, `Identity::decode`, `IdentityRequest::validate`.
- Name a fallible constructor `create`, or a more specific verb such as `parse`, `decode` or `open` when it describes the work better.
- Name a transformation that returns a changed copy for its meaning: `shifted_by`, `normalized`, `rescheduled`. Use `with_title` only for exactly a copy with the title replaced.

## Check

Check that a new or renamed type's namespace supplies its context and any category word adds meaning, and name the subsystem, contract or responsibility each new namespace stands for.
