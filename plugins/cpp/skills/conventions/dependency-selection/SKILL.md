---
name: dependency-selection
description: Use when deciding whether a C++ project needs a library or a backport, which one, how to add it with CMake FetchContent, or whether to write a helper yourself.
---

# C++ dependency selection

Owns what a C++ project depends on and how a source dependency is added through CMake. [Toolchain](../toolchain/SKILL.md) owns the build model the dependency joins.

## Order of choice

1. Use `std::` directly. A new project targets C++23 when its toolchain supports it, so nearly everything is `std::`. Know which version introduced what: `expected` C++23, `span` C++20, `optional` and `variant` C++17.
2. Use a backport only when the target standard lacks the feature, and drop it once the target standard has the type.
3. Write it yourself only when the standard lacks it, no well-known library covers it, and a wrapper clearly cleans up call sites.

- A library that must compile across a range of standards at once uses `nonstd::` everywhere, so one source spans them.
- Put your own helper in a personal header-only `stdx`-style library, only when the same gap in `std::` recurs across two or three projects, and create it when its first helper exists. On C++20 or later call `std::ranges` directly, since it covers thin algorithm wrappers.

## Backports

Take a missing type from the [`nonstd-lite`](https://github.com/nonstd-lite) family: single headers that alias to `std::` when it exists, so the spelling is the same on every standard.

| Need | Library | Spelling | In `std::` since |
| --- | --- | --- | --- |
| expected | expected-lite | `nonstd::expected` | C++23 |
| optional | optional-lite | `nonstd::optional` | C++17 |
| variant | variant-lite | `nonstd::variant` | C++17 |
| string_view | string-view-lite | `nonstd::string_view` | C++17 |
| span | span-lite | `nonstd::span` | C++20 |
| scope guard | scope-lite | `nonstd::scope_exit` | not in `std` |

## Ranges

- On C++20 or later use `std::ranges` directly: `std::ranges::sort(v)`, `std::ranges::find`, views, and C++23's `std::ranges::contains`.
- On C++14 or C++17 use range-v3 (header-only, `ranges::`, `ranges::views::`) for the full package, at the cost of big headers and slower compiles, or NanoRange (single header, `nano::`) for a slim C++20 ranges API. Neither aliases `std::ranges`, so use them only on old C++. Use range-v3 in place of Boost.Range.
- A view is lazy and doesn't own its source: nothing is computed until iteration, and it dangles if the source container dies.

## Adding a source dependency with CMake

When CMake owns a source dependency, fetch a pinned release or tag with `FetchContent`, never a floating branch (invariant). Mark its headers `SYSTEM` (the `FetchContent_Declare` option needs CMake 3.25, covered by the minimum in [toolchain](../toolchain/SKILL.md)), turn off its tests and packaging targets, and link its target as in [toolchain](../toolchain/SKILL.md).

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

For range-v3 the same shape uses `https://github.com/ericniebler/range-v3.git` and links `range-v3::range-v3`.

## Check

Check that the target standard doesn't already provide a library or helper, and that a new dependency is pinned to a tag or commit and linked as a target.
