---
slug: replace-data-value-with-object
title: "Replace Data Value with Object"
canonical_url: https://refactoring.guru/replace-data-value-with-object
description: "Problem: A class (or group of classes) contains a data field. The field has its own behavior and associated data.
Solution: Create a new class, place the old field and its behavior in the class, and store the object of the class in the original class."
---

# Replace Data Value with Object

**Canonical:** https://refactoring.guru/replace-data-value-with-object

A class (or group of classes) contains a data field. The field has its own behavior and associated data.

Create a new class, place the old field and its behavior in the class, and store the object of the class in the original class.

This refactoring is basically a special case of Extract Class. What makes it different is the cause of the refactoring.

In Extract Class, we have a single class that’s responsible for different things and we want to split up its responsibilities.
