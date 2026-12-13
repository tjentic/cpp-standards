# C++ standards

Conventions for coding agents writing or reviewing C++, published as the `cpp` plugin for Claude Code and Codex.

```mermaid
---
config:
  markdownAutoWrap: false
  flowchart:
    wrappingWidth: 400
---
flowchart TB
    Dev([Maintainer]):::outside
    Mkt[tjentic marketplace]:::outside
    Agent[Claude Code or Codex]:::outside
    CI[plugin-template check]:::outside
    subgraph Repo[cpp-standards]
        Plugin[cpp plugin]:::inside
        Skills[Convention skills]:::inside
    end

    Dev -->|1 writes and reviews| Skills
    Skills -->|2 listed in| Plugin
    Mkt -->|3 pins a commit of| Plugin
    Agent -->|4 loads and reads| Skills
    CI -->|5 checks layout and names| Plugin

    classDef inside fill:#1F6FEB,stroke:#0B3D91,color:#FFFFFF
    classDef outside fill:#F2CC60,stroke:#9A6700,color:#1F2328
```

| # | What moves |
| --- | --- |
| 1 | The maintainer writes each convention in full in one skill, as [`template:writing`](https://github.com/tommystandards/plugin-template/blob/main/plugins/template/skills/conventions/writing/SKILL.md) says |
| 2 | Both manifests list the skill folder, so both clients find every skill |
| 3 | The marketplace pins the commit a client installs. `cpp` isn't listed there yet |
| 4 | The agent lists each skill by its description and reads the one for the subject at hand |
| 5 | CI fails when a skill is misplaced, misnamed or not listed in a manifest |

## Using the conventions

Each convention lives in full in the skill that applies it, so invoking the skill loads the whole rule. Use the skills relevant to the change.

| Skill | What it covers |
| --- | --- |
| [`cpp:code-excerpts`](plugins/cpp/skills/conventions/code-excerpts/SKILL.md) | Quoting C++ source in reviews and explanations |
| [`cpp:code-style`](plugins/cpp/skills/conventions/code-style/SKILL.md) | Initialization, braces, constants, integer widths, comments, clang-format and clang-tidy |
| [`cpp:dependency-selection`](plugins/cpp/skills/conventions/dependency-selection/SKILL.md) | `std::` first, backports, ranges and CMake `FetchContent` |
| [`cpp:domain-design`](plugins/cpp/skills/conventions/domain-design/SKILL.md) | Records, values, entities, where an operation lives, validation, decoding and binary layouts |
| [`cpp:error-handling`](plugins/cpp/skills/conventions/error-handling/SKILL.md) | `std::expected`, error types and `noexcept` |
| [`cpp:mixins`](plugins/cpp/skills/conventions/mixins/SKILL.md) | CRTP providers and policy bases: names, order, macros, files and tests |
| [`cpp:naming`](plugins/cpp/skills/conventions/naming/SKILL.md) | Identifiers, type names, namespaces and operation names |
| [`cpp:project-layout`](plugins/cpp/skills/conventions/project-layout/SKILL.md) | Libraries, apps, tests, public headers and third-party code |
| [`cpp:testing`](plugins/cpp/skills/conventions/testing/SKILL.md) | Catch2, CTest, test tiers and regression tests |
| [`cpp:toolchain`](plugins/cpp/skills/conventions/toolchain/SKILL.md) | g++, gdb, C++23, CMake targets, presets, warnings and sanitizers |

The toolchain is g++ (GCC), CMake and gdb. Windows toolchains and APIs are not covered here.

### Load the conventions in an agent session

Every tjentic plugin is installed from one marketplace, `tommystandards/marketplace`, as `<name>@tjentic`, at the commit it pins. This repository publishes no marketplace of its own, and the `cpp` entry in the marketplace's [`plugins.toml`](https://github.com/tommystandards/marketplace/blob/main/plugins.toml) is still to be added. Until then, `cpp@tjentic` doesn't resolve.

Once it is listed, register the marketplace and install `cpp` in the intended checkout.

- **Claude Code.** Run `claude plugin marketplace add tommystandards/marketplace`, then `claude plugin install cpp@tjentic --scope local`.
- **Codex.** Run `codex plugin marketplace add tommystandards/marketplace`, then `codex plugin add cpp@tjentic`.

This plugin ships no hooks. For a pull request or working change, use [the shared `dev:review` skill](https://github.com/tommystandards/dev-standards) to review the whole change against its adopted standards.

## Layout

The one plugin, `cpp`, lives at `plugins/cpp/` and keeps its skills in `skills/conventions/<name>/SKILL.md`. Both manifests, `.claude-plugin/plugin.json` and `.codex-plugin/plugin.json`, list that folder. [plugin-template](https://github.com/tommystandards/plugin-template#how-a-publisher-is-laid-out) documents the structure and checks it in CI.

## Contributing

Read [AGENTS.md](AGENTS.md). Follow the shared `dev:adopting-conventions` task when proposing a shared rule.
