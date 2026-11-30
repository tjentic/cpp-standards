---
name: dependency-selection
description: Use when deciding whether a C++ project needs a library or a backport, which one, how to add it with CMake FetchContent, or whether to write a helper yourself.
---

# C++ dependency selection

Owns how a C++ project decides what to depend on, and how a source dependency is added through CMake. [Toolchain](../toolchain/SKILL.md) owns the build model the dependency joins.

## Agreed

### The order of choice

1. Use `std::` directly. A new project targets C++23 when its toolchain supports it, so nearly everything is `std::`.
2. Use a backport only when the standard you target lacks the feature.
3. Write it yourself only as a last resort: the standard lacks it, no well-known library covers it, and a wrapper clearly cleans up call sites.

Why: a backport on a modern compiler is only an alias to `std::`, so it is a dependency that buys nothing. Using `std::` directly also keeps you aware of which C++ version introduced what (`expected` is C++23, `span` is C++20, `optional` and `variant` are C++17), which a wrapper everywhere would hide. Source: [TJ Agents `cpp:libraries`](https://github.com/tj-agents/cpp/blob/5b116c470c951760f668825814cef0a5df11d763/.agents/base/contract/libraries/SKILL.md).

- Never add a backport to a project whose standard already has the type. Source: TJ Agents `cpp:libraries`.
- A library that must compile across a range of standards at once uses `nonstd::` everywhere, so one source spans them. This is rare, and it isn't the normal single-standard project. Source: TJ Agents `cpp:libraries`.
- Write your own helper in a personal header-only `stdx`-style library, and only when the same gap in `std::` recurs across two or three projects. Never create the library empty in advance. Don't hand-write a thin algorithm wrapper, or a utility library for it, on C++20 or later, because that reinvents `std::ranges`. Source: TJ Agents `cpp:libraries`.

### Backports

| Need | Library | Spelling | In `std::` since |
| --- | --- | --- | --- |
| expected | expected-lite | `nonstd::expected` | C++23 |
| optional | optional-lite | `nonstd::optional` | C++17 |
| variant | variant-lite | `nonstd::variant` | C++17 |
| string_view | string-view-lite | `nonstd::string_view` | C++17 |
| span | span-lite | `nonstd::span` | C++20 |
| scope guard | scope-lite | `nonstd::scope_exit` | not in `std` |

- Take a missing type from the [`nonstd-lite`](https://github.com/nonstd-lite) family. Each is a single header that aliases to `std::` when it exists and falls back otherwise, so the spelling is the same on every standard. Source: TJ Agents `cpp:libraries`.

### Ranges

- On C++20 or later use `std::ranges` directly: `std::ranges::sort(v)`, `std::ranges::find` and views, plus `std::ranges::contains`, which is C++23 only. Don't write `v.begin(), v.end()` wrappers. Source: TJ Agents `cpp:libraries`.
- On C++14 or C++17, use range-v3 (header-only, `ranges::` and `ranges::views::`), the prototype `std::ranges` came from, when you want the full package. Its cost is big headers and slower compiles. When you want a slim one on C++17, use NanoRange (single header, `nano::`), a C++17 implementation of the C++20 ranges API. Neither is a drop-in alias for `std::ranges`, so use them only on old C++. Don't use Boost.Range in new code, because range-v3 replaces it. Source: TJ Agents `cpp:libraries`.
- A view is lazy and doesn't own its source. Nothing is computed until you iterate, and if the source container dies the view dangles, like a dangling reference. Source: TJ Agents `cpp:libraries`.

### Adding a source dependency with CMake

- When CMake owns a source dependency, fetch a pinned release or tag with `FetchContent`, never a floating default branch. Mark its headers `SYSTEM` (the `SYSTEM` option of `FetchContent_Declare` needs CMake 3.25, which the minimum in [toolchain](../toolchain/SKILL.md) covers), and turn off its tests and packaging targets that you don't need. Link its target, as in [toolchain](../toolchain/SKILL.md). Why: a pinned tag gives the same build tomorrow, and `SYSTEM` keeps its warnings out of your build. Source: TJ Agents `cpp:build` and `cpp:libraries`.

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

Before adding a library or writing a helper, check that the standard you target doesn't already provide it. For a new dependency, check that it is pinned to a tag or commit and linked as a target.
