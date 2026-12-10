---
slug: change-unidirectional-association-to-bidirectional
title: "Change Unidirectional Association to Bidirectional"
canonical_url: https://refactoring.guru/change-unidirectional-association-to-bidirectional
description: "Problem: You have two classes that each need to use the features of the other, but the association between them is only unidirectional.
Solution: Add the missing association to the class that needs it."
---

# Change Unidirectional Association to Bidirectional

**Canonical:** https://refactoring.guru/change-unidirectional-association-to-bidirectional

You have two classes that each need to use the features of the other, but the association between them is only unidirectional.

Add the missing association to the class that needs it.

Originally the classes had a unidirectional association. But with time, client code needed access to both sides of the association.

Bidirectional associations are much harder to implement and maintain than unidirectional ones.
