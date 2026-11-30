---
name: testing
description: Use when writing, laying out or running C++ tests, including Catch2 cases, CTest registration, test targets, test tiers and regression tests.
---

# C++ testing

Owns C++ test frameworks, test targets, test tiers, what makes a useful case and how tests are run. [Project layout](../project-layout/SKILL.md) owns where the `tests/` directory sits, and [toolchain](../toolchain/SKILL.md) owns the presets that run them.

## Agreed

### Framework and targets

- Use Catch2 v3 with CTest for a new test suite, unless the repository has already standardized on another framework. Source: [TJ Agents `cpp:testing`](https://github.com/tj-agents/cpp/blob/5b116c470c951760f668825814cef0a5df11d763/.agents/base/contract/testing/SKILL.md).
- Put behaviour in a library target, and link that same target into the app and into its tests. Never compile a second copy of the production sources into the test executable. Why: a test of a copy proves nothing about the code that ships. Source: TJ Agents `cpp:testing`.
- Register Catch2 cases with `catch_discover_tests`, so CTest owns discovery and editors and CI work without a custom runner. Source: TJ Agents `cpp:testing`.
- Mirror the production structure under `tests/` and name the sources `*_test.cpp`. Keep a test-only helper inside the test target, and don't add a production API only to make a private detail observable. Why: a test that reaches into private details breaks whenever the details change. Source: TJ Agents `cpp:testing`.

### Tiers

- A unit test uses no real filesystem, process, network, database, message pump or operating-system UI. Test platform-neutral logic at that tier. Anything that starts or drives a real external boundary is an integration test, and is named and run as one. Platform-specific behaviour may need its own integration target, and isn't passed off as a unit test. Why: a tier's name tells the reader what a failure can mean. Source: TJ Agents `cpp:testing`.

### Cases

- Test observable contracts, boundary values, failure results, ownership and state transitions, not the code line by line. Prefer small explicit inputs to shared mutable fixtures. Source: TJ Agents `cpp:testing`.
- A regression test fails for the defect before the fix, and describes the behaviour, not the incident or its ticket number. Why: the test outlives the incident. Source: TJ Agents `cpp:testing`.
- Don't weaken or delete an assertion only to make a red run pass. Find out whether the implementation, the expectation or the test tier is wrong. Source: TJ Agents `cpp:testing`.

```text
cmake --build --preset dev
ctest --preset dev --output-on-failure
```

Run the focused preset while iterating, and report a failure with the test's name and its output.

## Check

Run the preset's build and `ctest`. For a new test, check that it links the production library, has no real external dependency at the unit tier, and would have failed before the fix.
