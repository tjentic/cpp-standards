# Namespace rule for features and domain nouns

| Fact | Value |
| --- | --- |
| Status | Proposed 4 Dec 2026 |
| Level | Brief: a convention change in a publisher (B2), reverts cleanly |
| Owner | Tommy |
| Changes | [`cpp:naming`](../plugins/cpp/skills/conventions/naming/SKILL.md), Namespaces section, already in place since [tommystandards/cpp-standards#10](https://github.com/tommystandards/cpp-standards/pull/10) |

### In 30 seconds

- The change restores Tommy's 23 Sep rule: not every feature or domain noun gets a namespace, and a cohesive subsystem may have one.
- It replaces the blanket ban that the trimming in c02ec1a introduced. Merged in #10, so this page records the decision and waits for Tommy's acceptance.
- A namespace never mirrors a file, build target or folder.

---

## 1. Requirements

| Part | Content |
| --- | --- |
| Problem | Commit c02ec1a made `cpp:naming` forbid every feature and domain-noun namespace. Tommy's 23 Sep rule forbade only giving every one its own. |
| For | Agents and contributors who name C++ namespaces under the `cpp` plugin. |
| Goals | A feature or domain noun gets a namespace when it is a cohesive subsystem, a shared contract or a distinct set of responsibilities, and not otherwise. |
| Non-goals | Any other change to the naming rules. |
| Constraints | The wording follows `template:writing`: a rule, with no rationale or source. |
| Done when | The cases in section 3 give the stated result. |
| Blast radius | B1 yes. B2 yes: every session that loads `cpp:naming` reads the rule. B3, B4 and B5 no. |
| Open questions | None. |

---

## 2. Design

The Namespaces section of `cpp:naming` gives a feature or domain noun a namespace only when it meets the criteria in its first bullet, and mirrors no file, build target or folder in the namespace tree. The `device::protocol::Identity` example stays.

| Choice | Chosen | Why |
| --- | --- | --- |
| Keep the ban | No | It contradicts the 23 Sep rule. |
| Allow any namespace | No | It permits a namespace per noun, which the 23 Sep rule forbids. |
| The criteria in the first bullet | Yes | They are Tommy's own, already in the skill. |

---

## 3. Tests

Review applies the Namespaces section to each case.

| Case | Result |
| --- | --- |
| A namespace for a cohesive subsystem, a shared contract or a distinct set of responsibilities | Accepted |
| A namespace for a domain noun meeting none of those criteria | Rejected |
| A namespace that mirrors a file, build target or folder | Rejected |

---

## 4. Risks

An agent may read "cohesive subsystem" loosely. The `device::protocol::Identity` example shows the boundary.
