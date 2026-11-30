---
name: domain-design
description: Use when choosing how to model C++ data and behaviour, including records, values, entities, where an operation lives, validation and decoding, binary layouts or the boundary between decisions and external effects.
---

# C++ domain design

Owns how C++ data and operations are modelled: which shape a type takes, which type owns an operation, where validation and decoding live, binary layouts, and the line between calculation and external effects. [Naming](../naming/SKILL.md) owns the names, [error handling](../error-handling/SKILL.md) owns error types, and [project layout](../project-layout/SKILL.md) owns folders.

## Agreed

### Starting point

- Start from the problem's own vocabulary and its real rules. A protocol utility may need only records and functions. Don't add a domain layer, a service class or a hierarchy because this skill was loaded. Why: the model should come from the problem, not from a pattern. Source: [TJ Agents `cpp:domain-design`](https://github.com/tj-agents/cpp/blob/5b116c470c951760f668825814cef0a5df11d763/.agents/base/contract/domain-design/SKILL.md).

### Choosing a shape

- Choose the shape from the contract. Data that can change independently is a `struct`. A type that must keep an invariant, with access it controls, is a `class`. A non-member helper lives in the type's namespace. Neither keyword implies inheritance. Why: C++ Core Guidelines C.2, C.4 and C.5. Source: TJ Agents `cpp:domain-design`.

| Role | Shape | Why introduce it |
| --- | --- | --- |
| Passive record | Public fields, with a static validation function or an associated helper as needed | Carry or collect data |
| Value with an invariant | Small class, controlled construction, value operations | Make an invalid state impossible to represent through the public API |
| Entity | A stable identity and explicit permitted transitions | Follow one thing while its attributes change |
| Stateful adapter | RAII ownership and a small operational interface | Own a file, connection, device, transaction or other external resource |

- A passive record may hold invalid input. Validation decides whether to accept it and doesn't turn the record into a validated value. A value with an invariant stays valid through construction, assignment, moves and every public operation. A validator followed by unrestricted field writes doesn't give that guarantee. Source: TJ Agents `cpp:domain-design`.
- Use the vocabulary of Domain-Driven Design (DDD) as modelling roles only. An entity has an identity that continues, a value is defined by its attributes, an aggregate is a consistency boundary, and a domain service is an operation that fits neither. None of them requires a base class, a suffix, a folder or a registration. Use an aggregate only when several pieces of state must obey one rule at one update boundary. Why: Evans, DDD Reference. The C++ spellings here are house decisions, not part of DDD. Source: TJ Agents `cpp:domain-design`.
- Define equality from what it means. Two appointments with equal times are still different appointments, so an entity is equal by identifier and a value is equal by its attributes. Don't default an entity's equality over all its fields without deciding which question it answers. Source: TJ Agents `cpp:domain-design`.

### Where an operation lives

- Keep a concept's data and its cohesive behaviour on the type that owns it: creation, decoding, validation, queries, transformations and permitted state changes. Use an instance method for the behaviour of an existing object, and a static member for an operation the type owns that has no receiver. Choose the owner from the concept and its contract, not from whether the function stores state or needs private access. Keep the supporting details private. Why: a reader finds what a type can do on the type. This is a house preference, and C.4 and C.5 don't require it. Source: TJ Agents `cpp:domain-design`; Tommy, 2026-09-27.
- Use an associated free function for an independent algorithm, an operation across peer types, an adapter whose dependencies don't belong to the type's contract, or an operation with no natural owner. Don't force one into an empty service class, give a type unrelated responsibilities, or add inheritance only to group operations. A DDD service with no state is an associated free function. Why: C.5 says where such helpers live and doesn't require every record operation to be free. Source: TJ Agents `cpp:domain-design`.
- Prefer `IdentityRequest::validate(request)` for a stateless check that belongs to one record and benefits from being found on it. A static member has no `this`, so the record is still an explicit argument, and `static` doesn't promise purity. A `const` member can also check its receiver. Public fields rule out neither spelling. Source: TJ Agents `cpp:domain-design`; Tommy, 2026-09-23.

### Validation and decoding

- Give a type one owner for its rules and its error vocabulary, and declare its errors beside it. When a representation is part of the type's own contract, give the type a static entry point such as `Identity::decode(bytes, profile)` or `parse(text)`. A definition in `identity.cpp` is still a member of `Identity`, and needs no separate decoder class. A dedicated error header is fine once the component has enough shared vocabulary, but a generic `validation.hpp` or `errors.hpp` shouldn't own unrelated rules. Why: one owner means one place to change a rule. Source: TJ Agents `cpp:domain-design`; Tommy, 2026-09-23.
- Check untrusted input at the boundary where it enters: length and framing before copying or converting, content before returning success. The returned value owns its data, unless the API promises a view and documents the source's lifetime. Source: TJ Agents `cpp:domain-design`.
- Keep checks only one operation uses private: a local helper, or a private static member defined in the owning `.cpp`. Expose a separate `validate(record)` only when callers must check records they already hold, and don't add a second public operation just to split a decoder into steps. Public data plus private functions is valid for a passive struct. Why: the helper stays out of the public API while the record stays passive, with fields callers still edit freely. This deliberately differs from C++ Core Guidelines C.8, which says to use `class` when any member is non-public. It is the source's rule, kept as a house decision. Test a private rule through the public operation. Source: TJ Agents `cpp:domain-design`.
- An adapter for an external representation, or an operation across several types, is its own component. It delegates to the owner's rules and doesn't copy them. Device discovery, resource acquisition and I/O stay with the device boundary. Source: TJ Agents `cpp:domain-design`; Tommy, 2026-09-23.

### Binary records

- For a record shared as bytes between programs, keep `static_assert`s on the total size and on every significant offset, plus the type-trait checks your targets support. Standard layout alone doesn't fix a cross-platform wire format, and a successful runtime check doesn't prove padding, field order or ABI compatibility. Ordinary static and non-virtual member functions don't change layout, trivial copyability or aggregate status. Why: the compiler checks the layout at build time, where nothing else does. Source: TJ Agents `cpp:domain-design` and `cpp:style`; [`class.prop`](https://eel.is/c++draft/class.prop) and [`dcl.init.aggr`](https://eel.is/c++draft/dcl.init.aggr).
- Decoding native bytes assumes the producer and the consumer agree on layout and byte order. A format that is independent of the platform needs explicit field encoding and decoding. Source: TJ Agents `cpp:domain-design`.
- Keep each consumer's real language and library baseline. When a shared layout serves programs with different baselines, the difference belongs in that project's own guidance, with identical definitions across translation units in each program. Conditional data fields and per-file feature switches don't replace ownership. Source: TJ Agents `cpp:domain-design`.

```cpp
// identity.hpp and identity.cpp, shown together.
#include <cstddef>
#include <cstdint>
#include <cstring>
#include <expected>
#include <span>
#include <type_traits>

namespace device::protocol {

inline constexpr std::uint32_t baseline_profile{0};
inline constexpr std::uint32_t alternate_profile{1};
inline constexpr std::size_t text_capacity{16};

enum class IdentityError { length, profile, text };  // success is carried by std::expected

struct Identity {
    std::uint32_t profile;
    char serial[text_capacity];

    /// Decode one record in the native layout the producer and consumer agree on.
    [[nodiscard]] static std::expected<Identity, IdentityError>
    decode(std::span<const std::byte> bytes, std::uint32_t requested_profile) noexcept;

private:
    static bool valid_text(std::span<const char, text_capacity> text) noexcept;
};

std::expected<Identity, IdentityError>
Identity::decode(std::span<const std::byte> bytes, std::uint32_t requested_profile) noexcept {
    if (bytes.size() != sizeof(Identity))
        return std::unexpected{IdentityError::length};

    Identity record{};
    std::memcpy(&record, bytes.data(), sizeof(record));
    if (record.profile != requested_profile ||
        (record.profile != baseline_profile && record.profile != alternate_profile))
        return std::unexpected{IdentityError::profile};
    if (!valid_text(record.serial))
        return std::unexpected{IdentityError::text};
    return record;
}

bool Identity::valid_text(std::span<const char, text_capacity> text) noexcept {
    constexpr unsigned char first_printable{0x20};
    constexpr unsigned char last_printable{0x7e};
    if (text.front() == '\0')
        return false;

    bool terminated{false};
    for (const char value : text) {
        if (value == '\0') {
            terminated = true;
        } else {
            const auto character{static_cast<unsigned char>(value)};
            if (terminated || character < first_printable || character > last_printable)
                return false;
        }
    }
    return terminated;  // no terminator means the text is invalid
}

static_assert(sizeof(Identity) == 20);
static_assert(offsetof(Identity, serial) == 4);
static_assert(std::is_standard_layout_v<Identity>);
static_assert(std::is_trivially_copyable_v<Identity>);
static_assert(std::is_aggregate_v<Identity>);

}  // namespace device::protocol
```

### Values and factories

- Build a value that can fail with a static factory that returns the value or a typed error. Give it no public default constructor and no later `init` step. An ordinary constructor is fine for infallible construction, or under the project's established exception policy. Don't require heap allocation or a factory class. Why: a value is complete or it doesn't exist, as in Abseil tip 42. Source: TJ Agents `cpp:domain-design`; [Abseil, factory functions](https://abseil.io/tips/42).
- Value semantics in C++ don't require an immutable interface. Prefer immutable values when that makes the code easier to reason about, and allow controlled mutation when the operation and its measured cost call for it. Don't use `const` data members to imitate immutability, because they disable assignment and useful moves. Say what state a moved-from object is valid in, and never return a view into a destroyed temporary. Why: Sean Parent, "Value Semantics". Source: TJ Agents `cpp:domain-design`; Tommy, 2026-09-23.

```cpp
#include <expected>

namespace calendar {

enum class WindowError { invalid_bounds, outside_day };

class TimeWindow {
public:
    [[nodiscard]] static std::expected<TimeWindow, WindowError>
    create(int start_minute, int end_minute) noexcept;

    [[nodiscard]] int start_minute() const noexcept { return start_minute_; }
    [[nodiscard]] int end_minute() const noexcept { return end_minute_; }

    /// Return a shifted copy, or an error when the result leaves the day.
    [[nodiscard]] std::expected<TimeWindow, WindowError> shifted_by(int minutes) const noexcept;

    bool operator==(const TimeWindow&) const = default;

private:
    static constexpr int minutes_per_day{24 * 60};

    TimeWindow(int start_minute, int end_minute) noexcept
        : start_minute_{start_minute}, end_minute_{end_minute} {}

    int start_minute_;
    int end_minute_;
};

inline std::expected<TimeWindow, WindowError> TimeWindow::create(int start_minute,
                                                                 int end_minute) noexcept {
    if (start_minute < 0 || start_minute >= end_minute || end_minute > minutes_per_day)
        return std::unexpected{WindowError::invalid_bounds};
    return TimeWindow{start_minute, end_minute};
}

inline std::expected<TimeWindow, WindowError> TimeWindow::shifted_by(int minutes) const noexcept {
    // Compare before adding, so an extreme int can't overflow.
    if (minutes < -start_minute_ || minutes > minutes_per_day - end_minute_)
        return std::unexpected{WindowError::outside_day};
    return TimeWindow{start_minute_ + minutes, end_minute_ + minutes};
}

/// Whether two half-open windows share any time. Touching endpoints don't overlap.
[[nodiscard]] inline bool overlaps(const TimeWindow& left, const TimeWindow& right) noexcept {
    return left.start_minute() < right.end_minute() && right.start_minute() < left.end_minute();
}

}  // namespace calendar
```

The `TimeWindow` above models minutes within one day and is not a calendar or time-zone API. `overlaps` is a free function because it needs only the public contract.

### Decisions and external effects

- Make a core calculation depend on explicit values. Read the clock, configuration and external data at the boundary, pass the facts in, and let the core return a decision or a proposed transition that the boundary applies. Why: a function that takes its inputs as arguments is easy to test, and one that reads global state isn't. Source: TJ Agents `cpp:domain-design`; Gary Bernhardt, "Functional Core, Imperative Shell"; C++ Core Guidelines F.8.
- Keep mutable state and I/O in coarse boundary components. An `AppointmentStore` can own a connection and offer `load` and `save`, while `calendar::overlaps` needs no connection. The application loads a snapshot, computes the decision and saves it. Keep atomicity and version checks at the persistence boundary, because a pure calculation doesn't stop two concurrent bookings from racing. Source: TJ Agents `cpp:domain-design`; Tommy, 2026-09-23.
- Keep boundaries as coarse as real ownership. Don't make a service class for each function, a generic manager for unrelated resources, or an interface for one trivial operation. Use a class when a resource's lifetime, an invariant or a real polymorphic contract calls for one. Source: TJ Agents `cpp:domain-design`.

## Evidence

- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines): C.2, C.4 and C.5 guide the choice of representation and where a function lives. C.40 and C.41 address invariants and construction. F.8 motivates pure functions. SF.20 ties namespaces to logical structure. NL.8 treats naming as a consistency choice. C.8 is the one rule above that is deliberately not followed.
- [C++ class properties](https://eel.is/c++draft/class.prop) and [aggregate rules](https://eel.is/c++draft/dcl.init.aggr): ordinary static and non-virtual member functions add no object state and don't disqualify a record.
- [Eric Evans, DDD Reference](https://www.domainlanguage.com/wp-content/uploads/2016/05/DDD_Reference_2015-03.pdf): entities, value objects, services, aggregates and factories supply the vocabulary. Using it without a mandatory `domain` folder is this plugin's C++ mapping.
- [Abseil, factory functions](https://abseil.io/tips/42): a production-library reason for complete construction instead of two-stage initialization. It doesn't require Abseil or its pointer-returning examples.
- [WG21 P0323R12](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2022/p0323r12.html): the specification and reasons for a value-or-error type.
- [Sean Parent, Value Semantics](https://sean-parent.stlab.cc/presentations/2013-09-24-value-semantics/value-semantics.pdf): value-oriented design complements resource ownership and doesn't mean every object has an immutable API.
- [Gary Bernhardt, Functional Core, Imperative Shell](https://www.destroyallsoftware.com/screencasts/catalog/functional-core-imperative-shell): separating calculation from external effects, adapted to C++ here.
- [Boost.URL parsing](https://www.boost.org/doc/libs/1_83_0/libs/url/doc/html/url/ref/boost__urls__parse_uri.html) and [its mutable URL example](https://github.com/boostorg/url): a real library mixes free parsing functions, typed results, observers and mutation. It shows variety, and isn't a dependency recommendation.

PascalCase types, snake_case functions, `create` as the default factory name, the optional `with_x`, static validation owned by the type, and a project namespace with meaningful nested boundaries are deliberate house choices. DDD and the C++ language don't require them.

## Check

For each new type, name its role in the table and what makes it a `struct` or a `class`. For each operation, name its owner, and say why it is a member or a free function. For a decoder, check the length before the copy and that its errors are the type's own. For a shared layout, check the size and offset assertions. In review, flag a service or manager class with no state or lifetime to justify it.
