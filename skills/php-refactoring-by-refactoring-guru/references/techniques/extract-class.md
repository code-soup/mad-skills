---
slug: extract-class
title: "Extract Class"
canonical_url: https://refactoring.guru/extract-class
description: "Problem: When one class does the work of two, awkwardness results.
Solution: Instead, create a new class and place the fields and methods responsible for the relevant functionality in it."
---

# Extract Class

**Canonical:** https://refactoring.guru/extract-class

When one class does the work of two, awkwardness results.

Instead, create a new class and place the fields and methods responsible for the relevant functionality in it.

Classes always start out clear and easy to understand. They do their job and mind their own business as it were, without butting into the work of other classes. But as the program expands, a method is added and then a field... and eventually, some classes are performing more responsibilities than ever envisioned.

This refactoring method will help maintain adherence to the Single Responsibility Principle. The code of your classes will be more obvious and understandable.
