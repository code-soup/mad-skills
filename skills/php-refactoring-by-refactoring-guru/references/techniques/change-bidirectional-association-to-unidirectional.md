---
slug: change-bidirectional-association-to-unidirectional
title: "Change Bidirectional Association to Unidirectional"
canonical_url: https://refactoring.guru/change-bidirectional-association-to-unidirectional
description: "Problem: You have a bidirectional association between classes, but one of the classes doesn’t use the other’s features.
Solution: Remove the unused association."
---

# Change Bidirectional Association to Unidirectional

**Canonical:** https://refactoring.guru/change-bidirectional-association-to-unidirectional

You have a bidirectional association between classes, but one of the classes doesn’t use the other’s features.

A bidirectional association is generally harder to maintain than a unidirectional one, requiring additional code for properly creating and deleting the relevant objects. This makes the program more complicated.

In addition, an improperly implemented bidirectional association can cause problems for garbage collection (in turn leading to memory bloat by unused objects).
