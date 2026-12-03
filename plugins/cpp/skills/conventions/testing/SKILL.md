---
name: testing
description: Use when writing, laying out or running C++ tests, including Catch2 cases, CTest registration, test targets, test tiers and regression tests.
---

# C++ testing

Owns test frameworks, targets, tiers, what makes a useful case and how tests run. [Project layout](../project-layout/SKILL.md) owns where `tests/` sits, and [toolchain](../toolchain/SKILL.md) owns the presets that run them.

## Framework and targets

- Use Catch2 v3 with CTest for a new suite, unless the repository has standardized on another framework.
- Put behaviour in a library target and link that same target into the app and its tests, so the test executable compiles no second copy of production sources (invariant).
- Register cases with `catch_discover_tests`, so CTest owns discovery.
- Mirror the production structure under `tests/` and name sources `*_test.cpp`. Keep a test-only helper inside the test target, and test private details through the public API.

## Tiers

A unit test uses no real filesystem, process, network, database, message pump or operating-system UI. Anything that starts or drives a real external boundary is an integration test, named and run as one. Platform-specific behaviour gets its own integration target.

## Cases

- Test observable contracts, boundary values, failure results, ownership and state transitions. Prefer small explicit inputs to shared mutable fixtures.
- A regression test fails for the defect before the fix and describes the behaviour, not the incident or ticket number.
- When a run is red, find whether the implementation, the expectation or the tier is wrong, and keep the assertion.

```text
cmake --build --preset dev
ctest --preset dev --output-on-failure
```

Run the focused preset while iterating, and report a failure with the test's name and output.

## Check

Run the preset's build and `ctest`. Check that a new test links the production library, has no real external dependency at the unit tier, and would have failed before the fix.
