---
name: code-excerpts
description: Use when quoting C++ code in a review, explanation, chat reply, pull request, issue or other written text.
---

# C++ code excerpts

Owns how C++ is quoted in an explanation.

Quote each file verbatim in its own `cpp` block at the top level of the answer, not inside a list item, under a line naming the file and starting line. Replace includes, header guards, namespace wrappers and other lines the point doesn't need with `...`.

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
