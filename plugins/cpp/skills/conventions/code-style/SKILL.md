---
name: code-style
description: Use when writing or reviewing C++ formatting, initialization, braces, constants, integer types, documentation comments, implementation comments or clang-tidy findings.
---

# C++ code style

Owns how C++ source is spelled and formatted: initialization, braces, constants, integer widths, comments, clang-format and clang-tidy. [Naming](../naming/SKILL.md) owns identifiers, and [domain design](../domain-design/SKILL.md) owns what a type or function is.

## Initialization

Construct with `{}`, not `()`, except where the meanings differ: `std::vector<int> v(10)` makes ten elements, `v{10}` one element with value 10. Write the one you mean.

## Constants

- Give every magic value (sentinel, id base, size, flag combination) a named `constexpr`, at the narrowest scope covering its uses: function-local, `static constexpr` member, namespace scope in the header for a component, or an anonymous namespace in a `.cpp` for file-local use. Widen it only when a second user appears.
- Put file-local helpers and constants in an anonymous `namespace { }`, not `static` declarations.

```cpp
std::size_t Archive::entry_count() const {
    constexpr std::uint32_t count_query{0xFFFFFFFF};  // its only user is this function
    return query(count_query);
}
```

## Integer widths

- Use an exact-width `<cstdint>` type only where an owned binary format, wire contract, register or ABI field requires that width, and let the field name say its role.
- Use a `using` alias to clarify a generic or platform-independent relationship, and a distinct wrapper type when the compiler must keep incompatible values apart.
- For binary layouts shared between programs, see the size and offset assertions in [domain design](../domain-design/SKILL.md).

## Braces

- Omit braces around a single-statement `if`, `else` or loop body and put the body on its own indented line. Keep braces when the body has several statements, wraps or is itself a control structure. If either branch of an `if`/`else` needs braces, give both braces.
- Set `AllowShortIfStatementsOnASingleLine: Never` and `AllowShortLoopsOnASingleLine: false` so `clang-format` keeps the body on its own line. It doesn't add or remove braces, so review checks them.

## Formatting

Format with `clang-format` using the project's `.clang-format`. A new project starts from these settings.

```yaml
BasedOnStyle: Google
ColumnLimit: 100
IndentWidth: 4
AccessModifierOffset: -4
PointerAlignment: Left
AllowShortFunctionsOnASingleLine: Inline
AllowShortIfStatementsOnASingleLine: Never
AllowShortLoopsOnASingleLine: false
SortIncludes: CaseInsensitive
```

## Comments

- Document the public API in headers (types, public and protected members, free functions) with `///` and `@param`, `@return`, `@tparam`, `@throws`, `@note`. Lead with a one-line summary and no `@brief`.
- Omit `@param` and `@return` when the name says it: a trivial getter gets a one-line summary. Spend words on preconditions, ownership, error or throw behaviour, units and lifetimes.
- Document struct fields with a trailing `///<` only where a field carries a contract (ownership, units, sentinels, preconditions) that its name doesn't restate. A small struct with self-explanatory fields needs one `///` summary.
- Private and implementation details get no Doxygen. A comment inside a function body is a rare, terse `//` saying why, not what.

```cpp
struct Buffer {
    std::byte* data;     ///< Owned by the caller; freed with release().
    std::size_t size;
    std::uint32_t tag;   ///< 0 means untagged.
};
```

## clang-tidy

- Run `clang-tidy` with the project's `.clang-tidy`. A new project starts from `bugprone-*`, `cppcoreguidelines-*`, `modernize-*`, `performance-*`, `portability-*` and `readability-*`, with `modernize-use-trailing-return-type`, `readability-identifier-length`, `cppcoreguidelines-avoid-magic-numbers`, `readability-magic-numbers`, `readability-braces-around-statements` and `portability-avoid-pragma-once` off, `HeaderFilterRegex: '(libs|app)/.*'` and `readability-implicit-bool-conversion.AllowPointerConditions: true`.
- The compiler wins a conflict: suppress a clang-tidy check that fights a compiler warning, such as one wanting a parameter named while `-Wunused-parameter` flags it.
- Triage each warning. Disable a wrong or inapplicable check in `.clang-tidy` with a comment saying why, and fix a legitimate finding in the code. A parameter named differently from its SDK declaration is fixed; a hook flagged "could be static" is suppressed, because a hook is an instance method by contract.

## Check

Run `clang-format --dry-run --Werror` and `clang-tidy` through the project's build. In review, check braces, unnamed or over-wide constants, `()` initialization, and public API without a summary comment.
