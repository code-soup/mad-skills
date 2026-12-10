---
slug: replace-inheritance-with-delegation
title: "Replace Inheritance with Delegation"
canonical_url: https://refactoring.guru/replace-inheritance-with-delegation
description: "Problem: You have a subclass that uses only a portion of the methods of its superclass (or it’s not possible to inherit superclass data).
Solution: Create a field and put a superclass object in it, delegate methods to the superclass object, and get rid of inheritance."
---

# Replace Inheritance with Delegation

**Canonical:** https://refactoring.guru/replace-inheritance-with-delegation

You have a subclass that uses only a portion of the methods of its superclass (or it’s not possible to inherit superclass data).

Create a field and put a superclass object in it, delegate methods to the superclass object, and get rid of inheritance.

Replacing inheritance with composition can substantially improve class design if:

Your subclass violates the Liskov substitution principle, i.e., if inheritance was implemented only to combine common code but not because the subclass is an extension of the superclass.
