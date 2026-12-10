---
slug: extract-superclass
title: "Extract Superclass"
canonical_url: https://refactoring.guru/extract-superclass
description: "Problem: You have two classes with common fields and methods.
Solution: Create a shared superclass for them and move all the identical fields and methods to it."
---

# Extract Superclass

**Canonical:** https://refactoring.guru/extract-superclass

You have two classes with common fields and methods.

Create a shared superclass for them and move all the identical fields and methods to it.

One type of code duplication occurs when two classes perform similar tasks in the same way, or perform similar tasks in different ways. Objects offer a built-in mechanism for simplifying such situations via inheritance. But oftentimes this similarity remains unnoticed until classes are created, necessitating that an inheritance structure be created later.
