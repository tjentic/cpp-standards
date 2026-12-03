---
name: domain-design
description: Use when choosing how to model C++ data and behaviour, including records, values, entities, where an operation lives, validation and decoding, binary layouts or the boundary between decisions and external effects.
---

# C++ domain design

Owns which shape a type takes, which type owns an operation, where validation and decoding live, binary layouts, and the line between calculation and external effects. [Naming](../naming/SKILL.md) owns names, [error handling](../error-handling/SKILL.md) error types, and [project layout](../project-layout/SKILL.md) folders.

## Starting point

Start from the problem's own vocabulary and real rules. A protocol utility may need only records and functions; add a domain layer, service class or hierarchy only when the problem calls for one.

## Choosing a shape

- Choose the shape from the contract. Data that can change independently is a `struct`. A type that keeps an invariant behind controlled access is a `class`. A non-member helper lives in the type's namespace. Neither keyword implies inheritance (C++ Core Guidelines C.2, C.4, C.5).

| Role | Shape | Why introduce it |
| --- | --- | --- |
| Passive record | Public fields, with a static validation function or an associated helper as needed | Carry or collect data |
| Value with an invariant | Small class, controlled construction, value operations | Make an invalid state impossible to represent through the public API |
| Entity | A stable identity and explicit permitted transitions | Follow one thing while its attributes change |
| Stateful adapter | RAII ownership and a small operational interface | Own a file, connection, device, transaction or other external resource |

- A passive record may hold invalid input; validation decides whether to accept it and doesn't make it a validated value. A value with an invariant stays valid through construction, assignment, moves and every public operation.
- Use Domain-Driven Design (DDD) vocabulary as modelling roles only: an entity has a continuing identity, a value is defined by its attributes, an aggregate is a consistency boundary, a domain service is an operation that fits neither. None requires a base class, suffix, folder or registration. Use an aggregate only when several pieces of state obey one rule at one update boundary.
- Define equality from what it means: an entity is equal by identifier, a value by its attributes. Decide which question an entity's equality answers before defaulting it over all fields.

## Where an operation lives

- Keep a concept's data and cohesive behaviour (creation, decoding, validation, queries, transformations, permitted state changes) on the type that owns it: an instance method for an existing object, a static member for an operation with no receiver. Choose the owner from the concept and its contract, not from whether the function stores state or needs private access. Keep supporting details private.
- Use an associated free function for an independent algorithm, an operation across peer types, an adapter whose dependencies aren't part of the type's contract, or an operation with no natural owner; a type keeps one cohesive responsibility, and operations are grouped by namespace. A stateless DDD service is an associated free function.
- Prefer `IdentityRequest::validate(request)` for a stateless check that belongs to one record. The record is still an explicit argument, `static` doesn't promise purity, and a `const` member can check its receiver too.

## Validation and decoding

- Give a type one owner for its rules and error vocabulary, with errors declared beside it. When a representation is part of the type's contract, give the type a static entry point such as `Identity::decode(bytes, profile)` or `parse(text)`; defined in `identity.cpp`, it is still a member and needs no decoder class. A dedicated error header suits a component with enough shared vocabulary; each rule lives with its owning type, not in a generic `validation.hpp` or `errors.hpp`.
- Check untrusted input where it enters: length and framing before copying or converting, content before returning success. The returned value owns its data, unless the API promises a view and documents the source's lifetime.
- Keep checks only one operation uses private: a local helper or a private static member defined in the owning `.cpp`. Expose `validate(record)` only when callers must check records they already hold, and keep a decoder as one public operation. Public data plus private functions is valid for a passive struct (a deliberate departure from Core Guidelines C.8). Test a private rule through the public operation.
- An adapter for an external representation, or an operation across several types, is its own component that delegates to the owner's rules. Device discovery, resource acquisition and I/O stay with the device boundary.

## Binary records

- For a record shared as bytes between programs, keep `static_assert`s on total size and every significant offset, plus the type-trait checks your targets support. Standard layout alone doesn't fix a cross-platform wire format, and a passing runtime check doesn't prove padding, field order or ABI compatibility. Ordinary static and non-virtual member functions don't change layout, trivial copyability or aggregate status.
- Decoding native bytes assumes producer and consumer agree on layout and byte order. A platform-independent format needs explicit field encoding and decoding.
- Keep each consumer's real language and library baseline. When a shared layout serves programs with different baselines, put the difference in that project's own guidance, with identical definitions across translation units in each program; conditional data fields and per-file feature switches don't replace ownership.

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

## Values and factories

- Build a value that can fail with a static factory returning the value or a typed error, with private construction, no public default constructor and no later `init` step, so a value is complete or absent. An ordinary constructor suits infallible construction or the project's established exception policy. A factory is a static function and needs no heap allocation.
- Value semantics don't require an immutable interface. Prefer immutable values when that eases reasoning, and allow controlled mutation when the operation and its measured cost call for it. Keep data members non-`const`, since `const` members disable assignment and useful moves. State the valid state of a moved-from object, and return views only of data that outlives the call.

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

## Decisions and external effects

- Make a core calculation depend on explicit values. Read the clock, configuration and external data at the boundary, pass the facts in, and let the core return a decision or proposed transition that the boundary applies (F.8).
- Keep mutable state and I/O in coarse boundary components. An `AppointmentStore` owns a connection and offers `load` and `save`, while `calendar::overlaps` needs no connection; the application loads a snapshot, computes the decision and saves it. Keep atomicity and version checks at the persistence boundary, because a pure calculation doesn't stop concurrent bookings racing.
- Keep boundaries as coarse as real ownership: one class per resource, invariant or real polymorphic contract.

PascalCase types, snake_case functions, `create` as the default factory name, the optional `with_x`, static validation owned by the type, and a project namespace with meaningful nested boundaries are house choices, not required by DDD or C++.

## Check

For each new type, name its role in the table and why it is a `struct` or a `class`. For each operation, name its owner and why it is a member or a free function. For a decoder, check the length before the copy and that its errors are the type's own. For a shared layout, check the size and offset assertions. Flag a service or manager class with no state or lifetime to justify it.
