---
name: naming
description: Use when naming or renaming a C++ type, concept, function, variable, member, constant or namespace.
---

# C++ naming

Owns how C++ identifiers, types and namespaces are named. [Code style](../code-style/SKILL.md) owns formatting, and [project layout](../project-layout/SKILL.md) owns file names.

## Agreed

### Identifiers

- Variables, functions and namespace components are `snake_case`. Types, classes and concepts are `PascalCase`. Why: the house style is idiomatic modern C++, not Google style. Source: [TJ Agents `cpp:style`](https://github.com/tj-agents/cpp/blob/5b116c470c951760f668825814cef0a5df11d763/.agents/base/contract/style/SKILL.md).
- A private member variable ends in an underscore: `name_`, not `m_name`. Why: the trailing mark shows a member inside a function body without a prefix in front of the name. Source: TJ Agents `cpp:style`.
- A constant has no prefix: `constexpr auto notes_filename = "notes.txt"`, not `k_notes_filename`. Why: the type and `constexpr` already say it is a constant. Source: TJ Agents `cpp:style`.

### Type names

- Name a type or concept with the clearest noun for what it is, and let the enclosing namespace supply the project and subsystem context. Never append a category label such as `Record`, `Data`, `Model`, `Info`, `Manager` or `Helper` as padding. Add one only when it tells the reader something the rest of the name doesn't. Why: a word that only names the kind of declaration repeats what the code already shows, while one that adds meaning earns its place. Source: Tommy, 2026-09-27 ([naming plan](https://github.com/tj-agents/cpp/blob/5b116c470c951760f668825814cef0a5df11d763/plans/cpp-design/CPP_NAMING_STANDARD_PLAN.md)), and 2026-11-30 (agreed wording: a category word is allowed when it adds meaning, not banned outright).
- Add a qualifier only when it separates representations or responsibilities that exist side by side at a boundary. `IdentityRequest` separates a request from `Identity`. `ContextConfig` separates configuration from a context. Why: the qualifier carries a real distinction the reader needs. Source: TJ Agents `cpp:style`; Tommy, 2026-09-27.
- Keep an established name whose qualifier carries that distinction. `winwrap::kernel::driver::Context` needs no repeated `driver`, because the namespace says it. `ObjectContext<T>` stays, because it names a wrapper and not the context itself. Why: renaming a name that already earns its words makes the code worse. Source: TJ Agents `cpp:style`; Tommy, 2026-09-27.
- Don't replace a clear domain noun with a generic one only to shorten its qualified name. Keep `Identity` and `IdentityRequest`. Why: the concept's own word is what a reader searches for. Source: TJ Agents `cpp:style` and [`cpp:domain-design`](https://github.com/tj-agents/cpp/blob/5b116c470c951760f668825814cef0a5df11d763/.agents/base/contract/domain-design/SKILL.md).

```cpp
namespace device::protocol {
struct Identity { ... };         // not DeviceIdentityRecord: the namespace says "device"
struct IdentityRequest { ... };  // the qualifier separates it from Identity
}
```

### Namespaces

- Put reusable and shared code in a stable top-level namespace owned by the project or library, and derive its snake_case name from that owner. Add a nested namespace when it names a cohesive subsystem, a shared contract or a distinct set of responsibilities. A known boundary can be explicit from the start. Why: the namespace is the context that lets type names stay short. Source: TJ Agents `cpp:style`; [TJ Agents design plan](https://github.com/tj-agents/cpp/blob/5b116c470c951760f668825814cef0a5df11d763/plans/cpp-design/CPP_DESIGN_STANDARDS_PLAN.md), Tommy, 2026-09-23.
- Don't give every feature or domain noun its own namespace, and don't mirror the folder tree. A file or a build target is not a reason for another namespace. `device::protocol::Identity` is in `protocol` because the client and the driver share that wire contract, and `Identity` alone doesn't need an `identity` namespace. Why: namespace depth is not a measure of scalability, and ownership is already shown by public headers and target dependencies. Source: TJ Agents `cpp:style` and `cpp:domain-design`; Tommy, 2026-09-23.
- Introduce a `domain` namespace only when the code has an explicit domain layer whose types must be told apart from protocol, persistence or presentation types. Why: otherwise the namespace names a layer that doesn't exist. Source: TJ Agents `cpp:style`.
- Qualify names at public and cross-namespace boundaries. In an implementation file, a narrow using-declaration or a namespace alias is fine when it helps local reading. Why: a reader of a header must see where a name comes from. Source: TJ Agents `cpp:style`.

### Operation names

- Name an operation with a verb for what it does: `query_identity`, `Identity::decode`, `IdentityRequest::validate`. Don't repeat the type's name in an operation its class or namespace already provides. Why: the qualified call already reads `Identity::decode`. Source: TJ Agents `cpp:domain-design`.
- Name a fallible constructor `create` when that is enough, and use a more specific verb such as `parse`, `decode` or `open` when it describes the work better. Why: callers see what is being made. Source: TJ Agents `cpp:domain-design`. The casing and `create` are house choices, not a claim that all C++ libraries use them.
- Name a transformation that returns a changed copy for its meaning: `shifted_by`, `normalized`, `rescheduled`. Use `with_title` only when it means exactly a copy with the title replaced. Why: `with_x` is not a universal C++ convention. Source: TJ Agents `cpp:domain-design`.

## Check

For a new or renamed type, check that its namespace supplies the context and that any category word in the name adds meaning. For a new namespace, name the subsystem, contract or responsibility it stands for.
