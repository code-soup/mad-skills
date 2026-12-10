---
slug: replace-magic-number-with-symbolic-constant
title: "Replace Magic Number with Symbolic Constant"
canonical_url: https://refactoring.guru/replace-magic-number-with-symbolic-constant
description: "Problem: Your code uses a number that has a certain meaning to it.
Solution: Replace this number with a constant that has a human-readable name explaining the meaning of the number."
---

# Replace Magic Number with Symbolic Constant

**Canonical:** https://refactoring.guru/replace-magic-number-with-symbolic-constant

Your code uses a number that has a certain meaning to it.

Replace this number with a constant that has a human-readable name explaining the meaning of the number.

A magic number is a numeric value that’s encountered in the source but has no obvious meaning. This “anti-pattern” makes it harder to understand the program and refactor the code.

Yet more difficulties arise when you need to change this magic number. Find and replace won’t work for this: the same number may be used for different purposes in different places, meaning that you will have to verify every line of code that uses this number.

## Examples (from page)

```
double potentialEnergy(double mass, double height) {
  return mass * height * 9.81;
}
```

```
static final double GRAVITATIONAL_CONSTANT = 9.81;

double potentialEnergy(double mass, double height) {
  return mass * height * GRAVITATIONAL_CONSTANT;
}
```

```
double PotentialEnergy(double mass, double height) 
{
  return mass * height * 9.81;
}
```

```
const double GRAVITATIONAL_CONSTANT = 9.81;

double PotentialEnergy(double mass, double height) 
{
  return mass * height * GRAVITATIONAL_CONSTANT;
}
```

```
function potentialEnergy($mass, $height) {
  return $mass * $height * 9.81;
}
```

```
define("GRAVITATIONAL_CONSTANT", 9.81);

function potentialEnergy($mass, $height) {
  return $mass * $height * GRAVITATIONAL_CONSTANT;
}
```
