---
slug: extract-subclass
title: "Extract Subclass"
canonical_url: https://refactoring.guru/extract-subclass
description: "Problem: A class has features that are used only in certain cases.
Solution: Create a subclass and use it in these cases."
---

# Extract Subclass

**Canonical:** https://refactoring.guru/extract-subclass

A class has features that are used only in certain cases.

Create a subclass and use it in these cases.

Your main class has methods and fields for implementing a certain rare use case for the class. While the case is rare, the class is responsible for it and it would be wrong to move all the associated fields and methods to an entirely separate class. But they could be moved to a subclass, which is just what we’ll do with the help of this refactoring technique.
