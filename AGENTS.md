# Working on C++ standards

Read [README.md](README.md). Write each convention in full in the skill that
applies it, `plugins/cpp/skills/conventions/<name>/SKILL.md`, opening with `Owns …`
and ending with a `Check` section. Write each rule as [template:writing](https://github.com/tommystandards/plugin-template/blob/main/plugins/template/skills/conventions/writing/SKILL.md) says. A
procedure that needs judgement goes in `skills/tasks/<name>/` beside it. The `cpp`
plugin lives under `plugins/`, and both of its manifests list its skill folders.
Use the shared `dev:adopting-conventions` task for changes to a shared rule.

A deterministic step, such as a project generator, is a script in `src/`, not a
skill. Follow the [documentation conventions](https://github.com/tommystandards/documentation-standards)
when writing prose.

There is no build. CI runs the
[plugin-template check](https://github.com/tommystandards/plugin-template) on every plugin.
To run it locally, check out plugin-template at the commit pinned in
[`.github/workflows/skills.yml`](.github/workflows/skills.yml), then from that
checkout:

```sh
uv run --locked python plugins/template/skills/tasks/new-skill/scripts/check_skills.py /path/to/cpp-standards
```

Compile every complete C++ example in a skill with `g++ -std=c++23 -Wall -Wextra`
before changing it.

## Merging

Until TJentic merges pull requests itself, agents merge their own once the required checks pass: merge the exact head that passed (`gh pr merge <number> --merge --match-head-commit <sha>`), and delete the branch only after the pull request shows `MERGED`. The grant itself is `merge = "agents"` in `.tjentic/config.toml`. Remove this section once TJentic reads that file. Source: Tommy, 2026-11-30.
