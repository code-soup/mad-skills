---
slug: replace-parameter-with-explicit-methods
title: "Replace Parameter with Explicit Methods"
canonical_url: https://refactoring.guru/replace-parameter-with-explicit-methods
description: "Problem: A method is split into parts, each of which is run depending on the value of a parameter.
Solution: Extract the individual parts of the method into their own methods and call them instead of the original method."
---

# Replace Parameter with Explicit Methods

**Canonical:** https://refactoring.guru/replace-parameter-with-explicit-methods

A method is split into parts, each of which is run depending on the value of a parameter.

Extract the individual parts of the method into their own methods and call them instead of the original method.

A method containing parameter-dependent variants has grown massive. Non-trivial code is run in each branch and new variants are added very rarely.

For each variant of the method, create a separate method. Run these methods based on the value of a parameter in the main method.

## Examples (from page)

```
void setValue(String name, int value) {
  if (name.equals("height")) {
    height = value;
    return;
  }
  if (name.equals("width")) {
    width = value;
    return;
  }
  Assert.shouldNeverReachHere();
}
```

```
void setHeight(int arg) {
  height = arg;
}
void setWidth(int arg) {
  width = arg;
}
```

```
void SetValue(string name, int value) 
{
  if (name.Equals("height")) 
  {
    height = value;
    return;
  }
  if (name.Equals("width")) 
  {
    width = value;
    return;
  }
  Assert.Fail();
}
```

```
void SetHeight(int arg) 
{
  height = arg;
}
void SetWidth(int arg) 
{
  width = arg;
}
```

```
function setValue($name, $value) {
  if ($name === "height") {
    $this->height = $value;
    return;
  }
  if ($name === "width") {
    $this->width = $value;
    return;
  }
  assert("Should never reach here");
}
```

```
function setHeight($arg) {
  $this->height = $arg;
}
function setWidth($arg) {
  $this->width = $arg;
}
```
