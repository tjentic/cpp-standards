---
name: error-handling
description: "Use when writing, changing or reviewing C++ that can fail or handles a failure: std::expected, an error enum or structured error, noexcept, or where a failure is logged."
---

# C++ error handling

Owns the result type, the error type, `noexcept` and where a failure is logged. [Domain design](../domain-design/SKILL.md) owns which type owns an error vocabulary, and [naming](../naming/SKILL.md) owns the names of fallible operations.

- Follow the repository's established error policy first.
- In C++23, return `std::expected<T, E>` from an operation that yields a result or a meaningful error, and `std::expected<void, E>` from a fallible check. Check the result before reading the value.
- Keep recoverable errors distinguishable: an enum for a closed set of failures, a small structured error when callers need context. List only failures in the enum, since `std::expected` carries success.
- Log or report a failure once, at the boundary.
- Mark a function `noexcept` only when justified: `std::expected` doesn't make an operation non-throwing, and allocation and called code keep their own contracts.
- Use C++23 library types only where the consumer builds as C++23, not on a C++17 ABI or in a restricted environment. A target whose public header exposes `std::expected` passes that on with `target_compile_features(<target> PUBLIC cxx_std_23)`.

```cpp
enum class ParseError { empty, not_a_number };

[[nodiscard]] std::expected<int, ParseError> parse_count(std::string_view text) noexcept;

if (const auto count{parse_count(input)}; count)
    use(*count);
else
    report(count.error());  // reported here, at the boundary
```

## Check

Check that a fallible signature shows how it fails, callers can tell the failures apart, the failure is reported once, and `noexcept` matches what the function does.
