---
name: mixins
description: Use when composing C++ behaviour through mixins, CRTP providers or policy base classes, including their names, order, macros, files and tests.
---

# C++ mixins

Owns how C++ mixins, CRTP behaviour providers and policy-style bases are chosen, named, ordered, organized and tested. A mixin is a general C++ composition pattern, and it doesn't imply domain-driven design or any application architecture. [Domain design](../domain-design/SKILL.md) owns modelling, and [naming](../naming/SKILL.md) owns names in general.

CRTP, the Curiously Recurring Template Pattern, is a class that derives from a base template instantiated with the class itself, so the base can call the derived class's members without virtual functions. In C++23, deducing `this` (`this Self&& self`, [P0847](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2021/p0847r7.html)) does the same job without the template parameter on the base, and g++ 16 supports it. The examples below use CRTP, as the source does.

## Agreed

### Choosing a mixin

- Use a mixin only when inheritance expresses mechanical composition of behaviour. When the behaviour needs its own identity, shared mutable state, replacement at run time or a lifetime separate from the host, use an ordinary member, a free function or an owning component instead. Source: [TJ Agents `cpp:mixins`](https://github.com/tj-agents/cpp/blob/5b116c470c951760f668825814cef0a5df11d763/.agents/base/contract/mixins/SKILL.md).
- Name a provider for the behaviour or role it adds, not for the mechanism. An `-able` name such as `FileDroppable` fits a real capability. Use natural role names such as `ConnectionObserver` and `CommandRouter` for observed events and protocol responsibilities, and don't force one suffix on every provider. Why: callers care what the provider does, not that it is a mixin. Source: TJ Agents `cpp:mixins`.
- Use a transparent `struct` for a stateless provider with no hidden invariant, and a `class` for one that owns controlled state or a lifetime rule. Inheritance decides neither. Don't expose state to make a provider look stateless, and don't turn a stateless one into a `class` only because it is a base. Source: TJ Agents `cpp:mixins`.

### Order and routing

- Make routing precedence part of the contract. A short-circuit chain is first-match-wins: the left operand runs first and the right only when the left returns false. When two providers can match one event, say which owns it, narrow the predicates, or state the precedence in the public contract. Don't let the base-list order or a fold expression's order become undocumented policy. Why: mixin order can change public behaviour. Source: TJ Agents `cpp:mixins`.
- Tell observers, which may all need notification, from handlers or routers, which may consume an event. Source: TJ Agents `cpp:mixins`.
- Review each composition for overlapping match conditions, an ordering assumption hidden in an alias, a base list or a parameter pack, one provider reading state another must set up, references, callbacks or views that outlive the host or another provider, and construction and destruction order when several bases own resources. Source: TJ Agents `cpp:mixins`.
- Prefer an explicit host operation when providers interact. When two behaviours must share a state machine or a lifetime invariant, one owning component is clearer than separate mixins with hidden coupling. Source: TJ Agents `cpp:mixins`.

```cpp
template <class Host>
struct FileDroppable {
    [[nodiscard]] bool try_handle(const Event& event) {
        const auto* drop{std::get_if<FileDrop>(&event)};
        if (drop == nullptr)
            return false;
        static_cast<Host&>(*this).on_file_drop(drop->path);
        return true;
    }
};

class Editor : public FileDroppable<Editor>, public CommandRouter<Editor> {
public:
    // The left operand runs first, so a file drop is never offered to the router.
    [[nodiscard]] bool dispatch(const Event& event) {
        return FileDroppable<Editor>::try_handle(event) ||
               CommandRouter<Editor>::try_handle(event);
    }
    void on_file_drop(std::string_view path);
    void on_command(std::string_view name);
};
```

### Files and macros

- Group headers and sources by the resource, protocol or subsystem that owns the behaviour, such as `include/acme/editor/file_drop.hpp`. Create a `mixins/` directory only when mixins form a real public library boundary, and don't create placeholder types to fill one. Source: TJ Agents `cpp:mixins`.
- A public template may include support headers, because its definition must reach consumers. Put implementation-only support under an owner-prefixed `detail/` path, such as `<acme/detail/file_drop_dispatch.hpp>`. `detail/` means no supported compatibility contract. It isn't access control. Keep paths independent of namespaces, and don't mirror `detail/` into a namespace in place of saying it is unsupported. Source: TJ Agents `cpp:mixins`.
- A macro can't live in a namespace. Give every library macro a library-specific prefix, define an implementation macro only around the expansion that needs it, and `#undef` it before the public header ends. Why: namespace qualification doesn't stop collisions or leaks. Source: TJ Agents `cpp:mixins`.
- Use a repeatable internal include fragment (an `.inc` file under `detail/`) only when one declaration list must be expanded in more than one form. It has no include guard, because repeating it is its contract, and it starts with `#error` when its setup macro is missing. Each include gets its own adjacent `#define` and `#undef`. Prefer a `constexpr` table, a template or a function when repeated preprocessing isn't needed. Source: TJ Agents `cpp:mixins`.

```cpp
// acme/detail/event_kinds.inc: no include guard, on purpose
#ifndef ACME_DETAIL_EVENT
#error "Define ACME_DETAIL_EVENT before including this internal fragment"
#endif
ACME_DETAIL_EVENT(file_drop)
ACME_DETAIL_EVENT(command)
```

```cpp
enum class EventKind {
#define ACME_DETAIL_EVENT(name) name,
#include <acme/detail/event_kinds.inc>
#undef ACME_DETAIL_EVENT
};
```

### Tests

- Test through the host's public operation, and not only by instantiating provider templates. Prove that each non-overlapping event reaches its behaviour, that an unhandled event falls through to the next provider, that overlapping conditions follow the documented first-match rule, that reordering providers changes behaviour only where the contract allows, that provider-owned state moves through the intended transitions, and that callbacks, references, views and resource-owning bases don't outlive their owners. A compile-only assertion can prove a composition constraint, but not which handler ran or whether a later one was shadowed. Source: TJ Agents `cpp:mixins`.
- Give a public header with a large template or preprocessor implementation a minimal translation unit that includes only that header, compiled with only the public target's advertised usage requirements. It finds missing direct includes, include-order dependencies and leaked macros. Don't include an `.inc` fragment in such a test, because it isn't a standalone API. Source: TJ Agents `cpp:mixins`.

```cpp
#include <acme/event_kind.hpp>

#if defined(ACME_DETAIL_EVENT)
#error "event_kind.hpp leaked an implementation macro"
#endif

int main() {}
```

## Check

For a new mixin, name the behaviour it adds and why a member or a free function wouldn't do. Check that overlapping providers have a stated precedence, that no macro leaks from a public header, and that the tests run through the host.
