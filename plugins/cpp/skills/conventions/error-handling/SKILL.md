---
name: error-handling
description: Use when a C++ function reports failure through std::expected, an error enum or a structured error, when declaring noexcept, or when deciding where a failure is logged.
---

# C++ error handling

Owns how a C++ operation reports failure: the result type, the error type, `noexcept` and where a failure is logged. [Domain design](../domain-design/SKILL.md) owns which type owns an error vocabulary, and [naming](../naming/SKILL.md) owns the names of fallible operations.

## Agreed

- Follow the repository's established error policy first. Source: [TJ Agents `cpp:domain-design`](https://github.com/tj-agents/cpp/blob/5b116c470c951760f668825814cef0a5df11d763/.agents/base/contract/domain-design/SKILL.md).
- In C++23, return `std::expected<T, E>` from an operation that yields a result or a meaningful error, and `std::expected<void, E>` from a fallible check. Check the result before reading the value. Why: the type shows in the signature that the call can fail and what the failure is. Source: TJ Agents `cpp:domain-design`; [WG21 P0323R12](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2022/p0323r12.html).
- Use an enum for a closed set of failures, and a small structured error when callers need context. Don't give the enum a `none` member, because `std::expected` already carries success. Why: a `none` value makes a failure type that can also mean success. Source: TJ Agents `cpp:domain-design`.
- Don't flatten a recoverable error into a `bool`, a string or an assertion when callers must tell the failures apart. Source: TJ Agents `cpp:domain-design`.
- Log or report a failure at the boundary, and don't repeat it at every return. Why: one failure then gives one diagnostic. Source: TJ Agents `cpp:domain-design`.
- `std::expected` doesn't make an operation non-throwing: allocation and the code it calls keep their own contracts. Mark a function `noexcept` only when that is justified. Source: TJ Agents `cpp:domain-design`.
- Use the consumer's real language and library baseline. A public header that exposes `std::expected` needs C++23, and its build target must pass that requirement on to consumers (`target_compile_features(<target> PUBLIC cxx_std_23)`). Don't put C++23 library types on a C++17 ABI or in a restricted environment. Source: TJ Agents `cpp:domain-design`.

```cpp
enum class ParseError { empty, not_a_number };  // no `none`: success is the expected's value

[[nodiscard]] std::expected<int, ParseError> parse_count(std::string_view text) noexcept;

if (const auto count{parse_count(input)}; count)
    use(*count);
else
    report(count.error());  // reported here, at the boundary
```

## Check

For a function that can fail, check that its signature shows how, that the callers can tell the failures apart, and that the failure is reported once. Check `noexcept` against what the function really does.
