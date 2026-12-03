---
name: domain-design
description: Use when choosing how to model C++ data and behaviour, including records, values, entities, where an operation lives, validation and decoding, binary layouts or the boundary between decisions and external effects.
---

# C++ domain design

Owns which shape a type takes, which type owns an operation, where validation and decoding live, binary layouts, and the line between calculation and external effects. [Naming](../naming/SKILL.md) owns names, [error handling](../error-handling/SKILL.md) error types, and [project layout](../project-layout/SKILL.md) folders.

Model the problem's own vocabulary and rules, adding a domain layer, service class or hierarchy only when the problem needs one.

## Shapes

Use a `struct` for data whose fields change independently and a `class` for a type that keeps an invariant behind controlled access; neither implies inheritance. Put non-member helpers in the type's namespace.

| Role | Shape | Use it to |
| --- | --- | --- |
| Passive record | Public fields, plus a static validation function or associated helper as needed | Carry or collect data |
| Value with an invariant | Small class, controlled construction, value operations | Make an invalid state unrepresentable through the public API |
| Entity | Stable identity, explicit permitted transitions | Follow one thing while its attributes change |
| Stateful adapter | RAII ownership, small operational interface | Own a file, connection, device, transaction or other external resource |

- A passive record may hold invalid input, and validating it doesn't make it a validated value. Keep a value with an invariant valid through construction, assignment, moves and every public operation.
- Use DDD terms (entity, value, aggregate, domain service) as modelling roles only, with no base class, suffix, folder or registration. Use an aggregate only when several pieces of state obey one rule at one update boundary.
- Define equality by meaning: an entity by identifier, a value by attributes. Decide which question an entity's equality answers before defaulting it over all fields.

## Where an operation lives

- Put a concept's cohesive behaviour (creation, decoding, validation, queries, transformations, permitted state changes) on its type: an instance method for an existing object, a static member when there is no receiver. Choose the owner by concept and contract, not by whether the function stores state or needs private access. Keep supporting details private.
- Use an associated free function, grouped by namespace, for an independent algorithm, an operation across peer types, an adapter whose dependencies aren't part of the type's contract, a stateless domain service, or an operation with no natural owner, so each type keeps one cohesive responsibility.
- Prefer a static `IdentityRequest::validate(request)` for a stateless check of one record; a `const` member checking its receiver also works.

## Validation and decoding

- Keep each rule and error with its owning type, not in a generic `validation.hpp` or `errors.hpp`; a dedicated error header suits only a component with enough shared vocabulary. When a representation is part of the type's contract, give the type a static entry point such as `Identity::decode(bytes, profile)` or `parse(text)`, defined in `identity.cpp`, with no decoder class.
- Check untrusted input where it enters: length and framing before copying or converting, content before returning success. Return a value that owns its data, unless the API promises a view and documents the source's lifetime.
- Keep a check that only one operation uses private, as a local helper or private static member in the owning `.cpp`; a passive struct may pair public data with private functions. Expose `validate(record)` only when callers must check records they already hold, and keep a decoder one public operation.
- Make an adapter for an external representation, or an operation across several types, its own component that delegates to the owner's rules. Keep device discovery, resource acquisition and I/O at the device boundary.

## Binary records

- For a record shared as bytes between programs, `static_assert` its total size, every significant offset and the type traits your targets support; standard layout and runtime checks don't prove padding, field order or ABI compatibility. Static and non-virtual member functions may be added, since they don't change layout, trivial copyability or aggregate status.
- Decode native bytes only where producer and consumer agree on layout and byte order; a platform-independent format encodes and decodes each field explicitly.
- Keep each consumer's real language and library baseline. When one layout serves programs with different baselines, record the difference in that project's own guidance and keep the definitions identical across each program's translation units, rather than using conditional data fields or per-file feature switches.

```cpp
enum class IdentityError { length, profile, text };

struct Identity {
    static constexpr std::size_t serial_size{16};

    std::uint32_t profile;
    char serial[serial_size];

    [[nodiscard]] static std::expected<Identity, IdentityError>
    decode(std::span<const std::byte> bytes, std::uint32_t requested_profile) noexcept;

private:
    static bool valid_text(std::span<const char, serial_size> text) noexcept;
};

static_assert(sizeof(Identity) == 20);
static_assert(offsetof(Identity, serial) == 4);
static_assert(std::is_standard_layout_v<Identity>);
static_assert(std::is_trivially_copyable_v<Identity>);
static_assert(std::is_aggregate_v<Identity>);
```

## Values and factories

- Build a value that can fail with a static factory (no heap allocation needed) returning the value or a typed error, behind a private constructor with no public default constructor or later `init` step, so a value is complete or absent. Use an ordinary constructor for infallible construction or under the project's established exception policy.
- Prefer immutable values where that eases reasoning, allowing controlled mutation when the operation and its measured cost call for it. Keep data members non-`const`, state a moved-from object's valid state, and return views only of data that outlives the call.

```cpp
#include <expected>

namespace calendar {

/// Why a window could not be built.
enum class WindowError { invalid_bounds, outside_day };

/// A half-open span of minutes within one day.
class TimeWindow {
public:
    /// Build a window, or `invalid_bounds` unless `0 <= start_minute < end_minute <= 24 * 60`.
    [[nodiscard]] static std::expected<TimeWindow, WindowError>
    create(int start_minute, int end_minute) noexcept {
        if (start_minute < 0 || start_minute >= end_minute || end_minute > minutes_per_day)
            return std::unexpected{WindowError::invalid_bounds};
        return TimeWindow{start_minute, end_minute};
    }

    /// The first minute of the window.
    [[nodiscard]] int start_minute() const noexcept { return start_minute_; }
    /// The minute after the last one in the window.
    [[nodiscard]] int end_minute() const noexcept { return end_minute_; }

    /// Return a shifted copy, or an error when the result leaves the day.
    [[nodiscard]] std::expected<TimeWindow, WindowError> shifted_by(int minutes) const noexcept {
        // Compare before adding, so an extreme int can't overflow.
        if (minutes < -start_minute_ || minutes > minutes_per_day - end_minute_)
            return std::unexpected{WindowError::outside_day};
        return TimeWindow{start_minute_ + minutes, end_minute_ + minutes};
    }

private:
    static constexpr int minutes_per_day{24 * 60};

    TimeWindow(int start_minute, int end_minute) noexcept
        : start_minute_{start_minute}, end_minute_{end_minute} {}

    int start_minute_;
    int end_minute_;
};

/// Whether two half-open windows share any time. Touching endpoints don't overlap.
[[nodiscard]] inline bool overlaps(const TimeWindow& left, const TimeWindow& right) noexcept {
    return left.start_minute() < right.end_minute() && right.start_minute() < left.end_minute();
}

}  // namespace calendar
```

`TimeWindow` models minutes within one day, not a calendar or time-zone API. `overlaps` is a free function across two peer values.

## Decisions and external effects

- Read the clock, configuration and external data at the boundary and pass the facts in, so a core calculation depends only on explicit values and returns a decision or proposed transition for the boundary to apply.
- Keep mutable state and I/O in coarse boundary components, one class per resource, invariant or real polymorphic contract: an `AppointmentStore` owns a connection and offers `load` and `save`, and the application loads a snapshot, computes the decision with `calendar::overlaps` and saves it. Keep atomicity and version checks at the persistence boundary.

## Check

Name each new type's role and why it is a `struct` or `class`, and each operation's owner and why it is a member or free function; check that a decoder checks length before copying and returns its type's own errors, a shared layout asserts size and offsets, and no service or manager class lacks state or a lifetime to justify it.
