---
slug: inline-class
title: "Inline Class"
canonical_url: https://refactoring.guru/inline-class
description: "Problem: A class does almost nothing and isn’t responsible for anything, and no additional responsibilities are planned for it.
Solution: Move all features from the class to another one."
---

# Inline Class

**Canonical:** https://refactoring.guru/inline-class

A class does almost nothing and isn’t responsible for anything, and no additional responsibilities are planned for it.

Move all features from the class to another one.

In the recipient class, create the public fields and methods present in the donor class. Methods should refer to the equivalent methods of the donor class.

Replace all references to the donor class with references to the fields and methods of the recipient class.
