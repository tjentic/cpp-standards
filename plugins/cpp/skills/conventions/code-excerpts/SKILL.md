---
name: code-excerpts
description: Use when quoting C++ source in a review, an explanation or another written answer.
---

# C++ code excerpts

Owns how C++ is quoted in an explanation.

Quote each file in its own top-level `cpp` block, at the top level of the answer rather than inside a list item, under a line naming the file and starting line. Copy the code verbatim, and replace includes, header guards, namespace wrappers and other lines the point doesn't need with `...`.

`src/widget/widget.cpp:12`

````cpp
...
void Widget::resize(Size size) {
  bounds_ = size;
  ...
}
````

## Check

Check that each excerpt names its file and line and is verbatim.
