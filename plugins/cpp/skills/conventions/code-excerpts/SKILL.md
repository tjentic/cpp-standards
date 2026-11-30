---
name: code-excerpts
description: Use when quoting C++ source in a review, an explanation or another written answer.
---

# C++ code excerpts

Owns how C++ is quoted in an explanation.

## Agreed

- Quote each file in its own top-level `cpp` block, never indented inside a list item, under a line that names the file and the starting line number. Copy the code verbatim. Replace includes, header guards, namespace wrappers and any other lines the point doesn't need with `...`. Why: a reader can find the code again and sees only the lines that matter. Source: [TJ Agents `cpp:explanation`](https://github.com/tj-agents/cpp/blob/5b116c470c951760f668825814cef0a5df11d763/.agents/base/contract/explanation/SKILL.md).

`src/widget/widget.cpp:12`

````cpp
...
void Widget::resize(Size size) {
  bounds_ = size;
  ...
}
````

## Check

For an answer with code excerpts, check that each names its file and line and that the code is verbatim.
