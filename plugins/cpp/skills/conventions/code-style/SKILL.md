---
name: code-style
description: Use when writing or reviewing C++ formatting, initialization, braces, constants, integer types, documentation comments, implementation comments or clang-tidy findings.
---

# C++ code style

Owns how C++ source is spelled and formatted: initialization, braces, constants, integer widths, comments, clang-format and clang-tidy. [Naming](../naming/SKILL.md) owns identifiers, and [domain design](../domain-design/SKILL.md) owns what a type or function is.

## Agreed

### Initialization

- Construct with `{}`, not `()`. The exception is a constructor whose meaning differs between the two: `std::vector<int> v(10)` makes ten elements, while `v{10}` makes one element with the value 10. Write the one you mean. Why: braces avoid the most vexing parse and refuse narrowing conversions. Source: [TJ Agents `cpp:style`](https://github.com/tj-agents/cpp/blob/5b116c470c951760f668825814cef0a5df11d763/.agents/base/contract/style/SKILL.md).

### Constants

- Give every magic value a named `constexpr`: a sentinel, an id base, a size, a flag combination. No bare literal at a call site. Put it at the narrowest scope that covers all its uses: function-local for one function, a `static constexpr` member for one class, namespace scope in the header for a component, and an anonymous namespace in a `.cpp` for file-local use. Widen it only when a second user appears. Why: the name explains the value, and a narrow scope keeps it next to its only user. Source: TJ Agents `cpp:style`.
- Put file-local helpers and constants in an anonymous `namespace { }`, not in `static` declarations. Source: TJ Agents `cpp:style`.

```cpp
std::size_t Archive::entry_count() const {
    constexpr std::uint32_t count_query{0xFFFFFFFF};  // its only user is this function
    return query(count_query);
}
```

### Integer widths

- Use an exact-width type from `<cstdint>` (`std::uint16_t`, `std::uint32_t`) only when an owned binary format, wire contract, register or ABI field requires that width, and let the field name say its role. Why: an exact width is a promise about layout, so spend it where layout matters. Source: TJ Agents `cpp:style`.
- Use a `using` alias when it makes a generic or platform-independent relationship clearer. Use a distinct wrapper type when incompatible values need separation the compiler enforces. Why: an alias is interchangeable with its underlying type, so it can't stop two kinds of value from being mixed. Source: TJ Agents `cpp:style`.
- For a binary layout shared between programs, see the size and offset assertions in [domain design](../domain-design/SKILL.md).

### Braces

- Omit braces around a single-statement `if`, `else` or loop body, and put the body on its own indented line. It suits guard clauses best. Keep braces when the body has several statements, wraps across lines or is itself a control structure. If either branch of an `if`/`else` needs braces, give both braces. The source gives no reason for omitting braces, only that clarity wins where the body is larger. Source: TJ Agents `cpp:style`.
- `clang-format` keeps a short body on its own line with `AllowShortIfStatementsOnASingleLine: Never` and `AllowShortLoopsOnASingleLine: false`. By default it doesn't add or remove braces, so review checks them. Source: TJ Agents `cpp:style`, which said clang-format enforces the braces. Tested with clang-format 23 and these settings, which leave `if (x) { h(); }` braced.

### Formatting

- Format with `clang-format` using the project's `.clang-format`. A new project starts from these settings. Source: [TJ Agents base `.clang-format`](https://github.com/tj-agents/cpp/blob/5b116c470c951760f668825814cef0a5df11d763/.agents/base/utility/scripts/templates/.clang-format.in), plus the two short-statement settings above.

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

### Comments

- Document the public API in headers (types, public and protected member functions, free functions) with triple-slash `///` and `@param`, `@return`, `@tparam`, `@throws` and `@note` commands. Lead with a one-line summary, and don't write `@brief`. Why: `///` is the form LLVM and Clang use, and it avoids the ` * ` gutter of a `/** … */` block. Source: TJ Agents `cpp:style`.
- Don't over-document. Omit `@param` and `@return` when the name says it, so a trivial getter gets a one-line summary and nothing more. Spend words on what isn't obvious: preconditions, ownership, error or throw behaviour, units and lifetimes. Source: TJ Agents `cpp:style`.
- Document a struct's fields with a trailing `///<` when they carry a contract that isn't obvious (ownership, units, sentinels, preconditions). For a small struct whose field names say everything, one `///` summary above bare fields is enough. Mixing is fine: add `///<` only where a field has a contract, and never write one that restates the field's name. Source: TJ Agents `cpp:style`.
- Don't use Doxygen on private or implementation details. Inside a function body a comment is a terse `//` that says why, not what, and is rare. Why: public API documentation and implementation comments do different jobs. Source: TJ Agents `cpp:style`.

```cpp
struct Buffer {
    std::byte* data;     ///< Owned by the caller; freed with release().
    std::size_t size;
    std::uint32_t tag;   ///< 0 means untagged.
};
```

### clang-tidy

- Run `clang-tidy` with the project's `.clang-tidy`. A new project starts from this check set: `bugprone-*`, `cppcoreguidelines-*`, `modernize-*`, `performance-*`, `portability-*` and `readability-*`, with `modernize-use-trailing-return-type`, `readability-identifier-length`, `cppcoreguidelines-avoid-magic-numbers`, `readability-magic-numbers`, `readability-braces-around-statements` and `portability-avoid-pragma-once` turned off, `HeaderFilterRegex: '(libs|app)/.*'` and `readability-implicit-bool-conversion.AllowPointerConditions: true`. Why: `readability-braces-around-statements` contradicts the brace rule above. The source records no reason for the other four. Source: [TJ Agents base `.clang-tidy`](https://github.com/tj-agents/cpp/blob/5b116c470c951760f668825814cef0a5df11d763/.agents/base/utility/scripts/templates/.clang-tidy.in).
- The compiler is the source of truth. When a clang-tidy check conflicts with a compiler warning, such as a check that wants a parameter named while `-Wunused-parameter` then flags it, suppress the check. Source: TJ Agents `cpp:style`.
- Triage each warning, and don't ignore them in bulk. Disable a check that is wrong or doesn't apply to the pattern in `.clang-tidy`, with a comment saying why. Fix a legitimate finding in the code. For example, a parameter named differently from the one its SDK declares is fixed, and a hook method flagged "could be static" is suppressed, because a hook is an instance method by contract. Source: TJ Agents `cpp:style`.

## Check

Run `clang-format --dry-run --Werror` and `clang-tidy` through the project's build. In review, check braces, constants without a name or at too wide a scope, `()` initialization, and public API without a summary comment.
