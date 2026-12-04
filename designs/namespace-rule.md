# Namespace rule for features and domain nouns

| Fact | Value |
| --- | --- |
| Status | Proposed 4 Dec 2026 |
| Level | Brief: a convention change in a publisher (B2), reverts cleanly |
| Owner | Tommy |
| Changes | [`cpp:naming`](../plugins/cpp/skills/conventions/naming/SKILL.md), Namespaces section |
| Links | [tjentic/cpp-standards#10](https://github.com/tjentic/cpp-standards/pull/10) |

### In 30 seconds

- The change restores Tommy's 23 Sep rule: not every feature or domain noun gets a namespace, and a cohesive subsystem may have one.
- It replaces a blanket ban on feature and domain-noun namespaces, which the trimming in c02ec1a introduced.
- A feature or domain noun gets a namespace only when it meets the criteria in the first bullet of the Namespaces section: a cohesive subsystem, a shared contract or a distinct set of responsibilities.
- A namespace never mirrors a file, build target or folder. The `device::protocol::Identity` example stays.

---

## 1. Requirements

| Part | Content |
| --- | --- |
| Problem | Commit c02ec1a made [`cpp:naming`](../plugins/cpp/skills/conventions/naming/SKILL.md) forbid every feature and domain-noun namespace. Tommy's 23 Sep rule forbade only giving every one its own. |
| For | Agents and contributors who name C++ namespaces under the `cpp` plugin. |
| Goals | A feature or domain noun gets a namespace when it is a cohesive subsystem, a shared contract or a distinct set of responsibilities, and not otherwise. |
| Non-goals | Any other change to the naming rules. |
| Constraints | The wording follows `template:writing`: a rule, with no rationale or source. |
| Done when | A reviewer applying the skill accepts a namespace for a cohesive subsystem, a shared contract or a distinct set of responsibilities, and rejects one that mirrors a file, build target or folder or that names a feature or domain noun meeting none of those criteria. |
| Blast radius | B1 yes. B2 yes: every session that loads `cpp:naming` reads the rule. B3, B4 and B5 no. |
| Open questions | None. |

---

## 2. Design

The Namespaces section of [`cpp:naming`](../plugins/cpp/skills/conventions/naming/SKILL.md) gives a feature or domain noun a namespace only when it meets the criteria in its first bullet, and mirrors no file, build target or folder in the namespace tree. The `device::protocol::Identity` example stays: `protocol` is a shared contract, and `identity` is not a namespace.

| Choice | Chosen | Rejected because |
| --- | --- | --- |
| Keep the ban | No | It contradicts the 23 Sep rule. |
| Allow any namespace | No | It permits a namespace per noun, which the 23 Sep rule forbids. |
| The criteria in the Namespaces section's first bullet | Yes | They are Tommy's own, already in the skill. |

---

## 3. Tests

Review applies the `Check` section of [`cpp:naming`](../plugins/cpp/skills/conventions/naming/SKILL.md), which asks for the subsystem, contract or responsibility each new namespace stands for, to the done-when cases above.

---

## 4. Risks

An agent may read "cohesive subsystem" loosely. The example in the skill shows the boundary.
