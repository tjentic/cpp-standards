---
name: dependency-selection
description: Use when choosing, adding, removing or reviewing a C++ library or backport, writing FetchContent in CMake, or deciding whether to write a helper yourself instead.
---

# C++ dependency selection

Owns what a C++ project depends on and how a source dependency is added through CMake. [Toolchain](../toolchain/SKILL.md) owns the build model the dependency joins.

## Order of choice

1. Use `std::` directly, on the standard the [toolchain](../toolchain/SKILL.md) targets; the backport table shows when each type arrived.
2. Use a backport only when the target standard lacks the feature, and drop it once the target has it.
3. Write it yourself only when the standard lacks it, no well-known library covers it, and a wrapper clearly cleans up call sites.

- Use `nonstd::` everywhere in a library that must compile across a range of standards at once.
- Put your own helpers in a personal header-only `stdx`-style library only once the same `std::` gap recurs across two or three projects, and create it with its first helper.

## Backports

Take a missing type from the [`nonstd-lite`](https://github.com/nonstd-lite) family, single headers that alias to `std::` where it exists.

| Need | Library | Spelling | In `std::` since |
| --- | --- | --- | --- |
| expected | expected-lite | `nonstd::expected` | C++23 |
| optional | optional-lite | `nonstd::optional` | C++17 |
| variant | variant-lite | `nonstd::variant` | C++17 |
| string_view | string-view-lite | `nonstd::string_view` | C++17 |
| span | span-lite | `nonstd::span` | C++20 |
| scope guard | scope-lite | `nonstd::scope_exit` | not in `std` |

## Ranges

- On C++20 or later, call `std::ranges` algorithms instead of writing begin/end wrappers: `std::ranges::sort(v)`, `std::ranges::find`, views, and C++23's `std::ranges::contains`.
- On C++14 or C++17, use range-v3 (`ranges::`, `ranges::views::`) for the full package at the cost of big headers and slower compiles, or NanoRange (`nano::`) for a slim single-header C++20 ranges API. Neither aliases `std::ranges`. Use range-v3 in place of Boost.Range.
- Keep a view's source alive while it is used: a view is lazy and doesn't own its source.

## Adding a source dependency with CMake

Fetch a CMake-owned source dependency with `FetchContent` at a pinned release tag or commit. Mark its headers `SYSTEM` (CMake 3.25, within the [toolchain](../toolchain/SKILL.md) minimum), turn off its tests and packaging targets, and link its target as the toolchain says.

```cmake
include(FetchContent)
FetchContent_Declare(expected-lite
    GIT_REPOSITORY https://github.com/nonstd-lite/expected-lite.git
    GIT_TAG <pin-a-tag>
    GIT_SHALLOW TRUE
    SYSTEM)
FetchContent_MakeAvailable(expected-lite)
# target_link_libraries(<target> PRIVATE nonstd::expected-lite)
```

For range-v3, use `https://github.com/ericniebler/range-v3.git` and link `range-v3::range-v3`.

## Check

Check that the target standard doesn't already provide a new library or helper, and that a new dependency is pinned to a tag or commit and linked as a target.
