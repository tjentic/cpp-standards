---
name: mixins
description: Use when composing C++ behaviour through mixins, CRTP providers or policy base classes, including their names, order, macros, files and tests.
---

# C++ mixins

Owns how mixins, CRTP behaviour providers and policy-style bases are chosen, named, ordered, organized and tested. A mixin is a general composition pattern, not an application architecture. [Domain design](../domain-design/SKILL.md) owns modelling, and [naming](../naming/SKILL.md) owns names in general.

CRTP is a class deriving from a base template instantiated with itself, so the base calls derived members without virtual functions. In C++23, deducing `this` ([P0847](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2021/p0847r7.html)) does the same without the template parameter, and g++ 16 supports it. The examples use CRTP.

## Choosing a mixin

- Use a mixin only when inheritance expresses mechanical composition of behaviour. Behaviour that needs its own identity, shared mutable state, run-time replacement or a separate lifetime is an ordinary member, a free function or an owning component.
- Name a provider for the behaviour or role it adds, not the mechanism: `FileDroppable` for a real capability, `ConnectionObserver` or `CommandRouter` for observed events and protocol roles, each with the suffix that fits.
- A stateless provider with no hidden invariant is a transparent `struct`, even as a base; one that owns controlled state or a lifetime rule is a `class`. Inheritance decides neither, and state stays private when it exists rather than being exposed to look stateless.

## Order and routing

- Routing precedence is part of the contract. A short-circuit chain is first-match-wins: the left operand runs first and the right only when the left returns false. When two providers can match one event, say which owns it, narrow the predicates, or state the precedence in the public contract, so base-list or fold-expression order is never undocumented policy.
- Observers may all need notification; handlers and routers may consume an event.
- Review each composition for overlapping match conditions, an ordering assumption hidden in an alias, base list or parameter pack, one provider reading state another must set up, references, callbacks or views outliving the host or another provider, and construction and destruction order when several bases own resources.
- Prefer an explicit host operation when providers interact. Behaviours sharing a state machine or lifetime invariant belong in one owning component.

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

## Files and macros

- Group headers and sources by the resource, protocol or subsystem that owns the behaviour, such as `include/acme/editor/file_drop.hpp`. Create `mixins/` when there is a real public library boundary, holding real types only.
- A public template may include support headers, since its definition must reach consumers. Put implementation-only support under an owner-prefixed `detail/` path such as `<acme/detail/file_drop_dispatch.hpp>`. `detail/` means no supported compatibility contract and isn't access control. Keep paths independent of namespaces.
- Give every library macro a library-specific prefix, define an implementation macro only around the expansion that needs it, and `#undef` it before the public header ends, so no macro leaks from a public header (invariant).
- Use a repeatable internal include fragment (an `.inc` under `detail/`) only when one declaration list expands in more than one form. It has no include guard, starts with `#error` when its setup macro is missing, and each include gets its own adjacent `#define` and `#undef`. Prefer a `constexpr` table, a template or a function.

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

## Tests

- Test through the host's public operation, not only by instantiating provider templates. Prove that each non-overlapping event reaches its behaviour, an unhandled event falls through to the next provider, overlapping conditions follow the documented first-match rule, reordering changes behaviour only where the contract allows, provider-owned state follows the intended transitions, and callbacks, references, views and resource-owning bases don't outlive their owners. A compile-only assertion proves a composition constraint, not which handler ran.
- Give a public header with a large template or preprocessor implementation a minimal translation unit that includes only that header, compiled with only the public target's usage requirements, to find missing includes, include-order dependencies and leaked macros. It includes only public headers.

```cpp
#include <acme/event_kind.hpp>

#if defined(ACME_DETAIL_EVENT)
#error "event_kind.hpp leaked an implementation macro"
#endif

int main() {}
```

## Check

Name the behaviour a new mixin adds and why a member or free function wouldn't do. Check that overlapping providers have a stated precedence, no macro leaks from a public header, and tests run through the host.
