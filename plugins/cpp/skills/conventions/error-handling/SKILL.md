---
name: error-handling
description: Use when a C++ function reports failure through std::expected, an error enum or a structured error, when declaring noexcept, or when deciding where a failure is logged.
---

# C++ error handling

Owns the result type, the error type, `noexcept` and where a failure is logged. [Domain design](../domain-design/SKILL.md) owns which type owns an error vocabulary, and [naming](../naming/SKILL.md) owns the names of fallible operations.

- Follow the repository's established error policy first.
- In C++23, return `std::expected<T, E>` from an operation that yields a result or a meaningful error, and `std::expected<void, E>` from a fallible check. Check the result before reading the value.
- Use an enum for a closed set of failures, and a small structured error when callers need context. Give the enum no `none` member, because `std::expected` carries success.
- Keep recoverable errors distinguishable with an enum or structured error.
- Log or report a failure once, at the boundary.
- Mark a function `noexcept` only when that is justified: `std::expected` doesn't make an operation non-throwing, and allocation and called code keep their own contracts.
- Use the consumer's real language and library baseline: C++23 library types go only where the consumer builds as C++23, never on a C++17 ABI or in a restricted environment. A public header that exposes `std::expected` needs C++23, and its target passes that on: `target_compile_features(<target> PUBLIC cxx_std_23)`.

```cpp
enum class ParseError { empty, not_a_number };  // no `none`: success is the expected's value

[[nodiscard]] std::expected<int, ParseError> parse_count(std::string_view text) noexcept;

if (const auto count{parse_count(input)}; count)
    use(*count);
else
    report(count.error());  // reported here, at the boundary
```

## Check

Check that a fallible signature shows how it fails, callers can tell the failures apart, the failure is reported once, and `noexcept` matches what the function does.
