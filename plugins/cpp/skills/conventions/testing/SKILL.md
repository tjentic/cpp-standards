---
name: testing
description: Use when writing, laying out or running C++ tests, including Catch2 cases, CTest registration, test targets, test tiers and regression tests.
---

# C++ testing

Owns test frameworks, targets, tiers, what makes a useful case and how tests run. [Project layout](../project-layout/SKILL.md) owns where `tests/` sits, and [toolchain](../toolchain/SKILL.md) owns the presets that run them.

## Framework and targets

- Use Catch2 v3 with CTest for a new suite, unless the repository has standardized on another framework.
- Put behaviour in a library target and link that same target into the app and its tests, so the test executable compiles no second copy of production sources.
- Register cases with `catch_discover_tests`.
- Mirror the production structure under `tests/`, name sources `*_test.cpp`, keep test-only helpers inside the test target, and test private details through the public API.

## Tiers

Keep unit tests free of the real filesystem, processes, network, databases, message pumps and operating-system UI. Name and run anything that starts or drives a real external boundary as an integration test, and give platform-specific behaviour its own integration target.

## Cases

- Test observable contracts, boundary values, failure results, ownership and state transitions, with small explicit inputs over shared mutable fixtures.
- Make a regression test fail for the defect before the fix, and have it describe the behaviour, not the incident or ticket number.
- On a red run, find whether the implementation, the expectation or the tier is wrong. Change an assertion only when its expectation is wrong, never just to make the run pass.
- Run the focused preset while iterating, and report a failure with the test's name and output.

## Check

Run the preset's build and `ctest --preset <preset> --output-on-failure`, and check that a new test links the production library, has no real external dependency at the unit tier, and would have failed before the fix.
