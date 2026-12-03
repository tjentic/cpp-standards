---
name: code-style
description: Use when writing or reviewing C++ formatting, initialization, braces, constants, integer types, documentation comments, implementation comments or clang-tidy findings.
---

# C++ code style

Owns how C++ source is spelled and formatted: initialization, braces, constants, integer widths, comments, clang-format and clang-tidy. [Naming](../naming/SKILL.md) owns identifiers, and [domain design](../domain-design/SKILL.md) owns what a type or function is.

## Initialization

Construct with `{}`, and with `()` only where the meanings differ and you mean the `()` one: `std::vector<int> v(10)` holds ten elements, `v{10}` one element of 10.

## Constants

- Give every magic value (sentinel, id base, size, flag combination) a named `constexpr` at the narrowest scope covering its uses: function-local, a `static constexpr` member, namespace scope in the component's header, or an anonymous namespace in a `.cpp` for file-local use. Widen it only when a second user appears.
- Put file-local helpers and constants in an anonymous `namespace { }` rather than `static` declarations.

## Integer widths

- Use an exact-width `<cstdint>` type only where an owned binary format, wire contract, register or ABI field requires that width, and let the field name say its role.
- Use a `using` alias to clarify a generic or platform-independent relationship, and a distinct wrapper type when the compiler must keep incompatible values apart.
- Assert shared binary layouts as [domain design](../domain-design/SKILL.md) says.

## Braces

- Omit braces around a single-statement `if`, `else` or loop body, putting the body on its own indented line. Brace a body that has several statements, wraps or is itself a control structure, and brace both branches of an `if`/`else` when either needs them.
- Review braces by hand: `clang-format` keeps the body on its own line but doesn't add or remove braces.

## Formatting

Format with `clang-format` and the project's `.clang-format`. A new project starts from:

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

- Document the public API in headers (types, public and protected members, free functions) with `///` and `@param`, `@return`, `@tparam`, `@throws`, `@note`, leading with a one-line summary and no `@brief`. Use Doxygen for the public API only.
- Omit `@param` and `@return` when the name says it, so a trivial getter gets a one-line summary. Spend words on preconditions, ownership, error or throw behaviour, units and lifetimes.
- Give a struct field a trailing `///<` only when it carries a contract (ownership, units, sentinels, preconditions) its name doesn't say; a small struct of self-explanatory fields gets one `///` summary.
- Inside a function body, write a comment rarely, as a terse `//` saying why.

```cpp
struct Buffer {
    std::byte* data;     ///< Owned by the caller; freed with release().
    std::size_t size;
    std::uint32_t tag;   ///< 0 means untagged.
};
```

## clang-tidy

- Run `clang-tidy` with the project's `.clang-tidy`. A new project enables `bugprone-*`, `cppcoreguidelines-*`, `modernize-*`, `performance-*`, `portability-*` and `readability-*`; disables `modernize-use-trailing-return-type`, `readability-identifier-length`, `cppcoreguidelines-avoid-magic-numbers`, `readability-magic-numbers`, `readability-braces-around-statements` and `portability-avoid-pragma-once`; and sets `HeaderFilterRegex: '(libs|app)/.*'` and `readability-implicit-bool-conversion.AllowPointerConditions: true`.
- Let the compiler win a conflict: suppress a clang-tidy check that fights a compiler warning, such as one wanting a parameter named while `-Wunused-parameter` flags it.
- Triage each warning: fix a legitimate finding in the code, and disable a wrong or inapplicable check in `.clang-tidy` with a comment saying why. For example, rename a parameter that differs from its SDK declaration, but suppress "could be static" on a hook, which is an instance method by contract.

## Check

Run `clang-format --dry-run --Werror` and `clang-tidy` through the project's build, and review braces, unnamed or over-wide constants, `()` initialization, and public API without a summary comment.
