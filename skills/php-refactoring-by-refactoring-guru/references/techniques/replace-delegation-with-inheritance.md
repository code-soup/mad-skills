---
slug: replace-delegation-with-inheritance
title: "Replace Delegation with Inheritance"
canonical_url: https://refactoring.guru/replace-delegation-with-inheritance
description: "Problem: A class contains many simple methods that delegate to all methods of another class.
Solution: Make the class a delegate inheritor, which makes the delegating methods unnecessary."
---

# Replace Delegation with Inheritance

**Canonical:** https://refactoring.guru/replace-delegation-with-inheritance

A class contains many simple methods that delegate to all methods of another class.

Make the class a delegate inheritor, which makes the delegating methods unnecessary.

Delegation is a more flexible approach than inheritance, since it allows changing how delegation is implemented and placing other classes there as well. Nonetheless, delegation stops being beneficial if you delegate actions to only one class and all of its public methods.

In such a case, if you replace delegation with inheritance, you cleanse the class of a large number of delegating methods and spare yourself from needing to create them for each new delegate class method.
