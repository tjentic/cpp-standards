---
name: mixins
description: Use when composing C++ behaviour through mixins, CRTP providers or policy base classes, including their names, order, macros, files and tests.
---

# C++ mixins

Owns how mixins, CRTP behaviour providers and policy-style bases are chosen, named, ordered, organized and tested. [Domain design](../domain-design/SKILL.md) owns modelling, and [naming](../naming/SKILL.md) owns names in general.

On C++23, deducing `this` ([P0847](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2021/p0847r7.html)) gives CRTP's static dispatch without the template parameter; g++ 16 supports it.

## Choosing a mixin

- Use a mixin only when inheritance expresses mechanical composition of behaviour, as a pattern rather than an application architecture. Make behaviour that needs its own identity, shared mutable state, run-time replacement or a separate lifetime an ordinary member, a free function or an owning component.
- Name a provider for the behaviour or role it adds, not the mechanism: `FileDroppable` for a capability, `ConnectionObserver` or `CommandRouter` for observed events and protocol roles.
- Give a CRTP base a private defaulted constructor and `friend Host;`, and give the host a public defaulted constructor, so only the host constructs the base and `Host{}` still compiles.
- Make a stateless provider with no hidden invariant a transparent `struct`, even as a base, and one that owns controlled state or a lifetime rule a `class` that keeps that state private.

## Order and routing

- Treat routing precedence as contract: a short-circuit chain is first-match-wins. When two providers can match one event, say which owns it, narrow the predicates, or state the precedence in the public contract, so base-list or fold-expression order is never undocumented policy.
- Observers may all need notification; a handler or router may consume an event.
- Review each composition for overlapping match conditions; an ordering assumption hidden in an alias, base list or parameter pack; one provider reading state another must set up; references, callbacks or views outliving the host or another provider; and construction and destruction order when several bases own resources.
- Prefer an explicit host operation when providers interact, and put behaviours that share a state machine or lifetime invariant in one owning component.

```cpp
/// Handles file-drop events for a host that provides `on_file_drop`.
template <class Host>
struct FileDroppable {
    /// Handle a file drop and return true, or return false for any other event.
    [[nodiscard]] bool try_handle(const Event& event) {
        const auto* drop{std::get_if<FileDrop>(&event)};
        if (drop == nullptr)
            return false;
        static_cast<Host&>(*this).on_file_drop(drop->path);
        return true;
    }

private:
    FileDroppable() = default;
    friend Host;
};

/// An editor that routes events through its mixins.
class Editor : public FileDroppable<Editor>, public CommandRouter<Editor> {
public:
    /// Construct an editor; declared so `Editor{}` can reach the mixins' private constructors.
    Editor() = default;

    /// Offer the event to `FileDroppable` first, then `CommandRouter`: a file drop is never
    /// offered to the router.
    [[nodiscard]] bool dispatch(const Event& event) {
        return FileDroppable<Editor>::try_handle(event) ||
               CommandRouter<Editor>::try_handle(event);
    }
    /// Open the dropped file.
    void on_file_drop(std::string_view path);
    /// Run the named command.
    void on_command(std::string_view name);
};
```

## Files and macros

- Group headers and sources by the owning resource, protocol or subsystem, such as `include/acme/editor/file_drop.hpp`. Create `mixins/` only at a real public library boundary, for real types only.
- Let a public template include its support headers. Put implementation-only support under an owner-prefixed `detail/` path such as `<acme/detail/file_drop_dispatch.hpp>`; `detail/` carries no compatibility contract and isn't access control. Keep paths independent of namespaces.
- Give every library macro a library-specific prefix, define an implementation macro only around the expansion that needs it, and `#undef` it before the public header ends.
- Prefer a `constexpr` table, a template or a function to a repeatable include fragment. Use one (an `.inc` under `detail/`) only when one declaration list expands in more than one form: give it no include guard and an opening `#error` when its setup macro is missing, and wrap each include in its own adjacent `#define` and `#undef`.

## Tests

- Test through the host's public operation, beyond instantiating provider templates, proving that each non-overlapping event reaches its behaviour, an unhandled event falls through to the next provider, overlapping conditions follow the documented first-match rule, reordering changes behaviour only where the contract allows, provider-owned state follows its intended transitions, and callbacks, references, views and resource-owning bases don't outlive their owners. A compile-only assertion proves a composition constraint, not which handler ran.
- Give each public header with a large template or preprocessor implementation a minimal translation unit that includes only that header, compiled with only the public target's usage requirements, to catch missing includes, include-order dependencies and leaked macros. Reach an `.inc` fragment only through the public header that expands it.

```cpp
#include <acme/event_kind.hpp>

#if defined(ACME_DETAIL_EVENT)
#error "event_kind.hpp leaked an implementation macro"
#endif

int main() {}
```

## Check

Name the behaviour a new mixin adds and why a member or free function wouldn't do, and check that overlapping providers have a stated precedence, no macro leaks from a public header, and tests run through the host.
