---
slug: move-field
title: "Move Field"
canonical_url: https://refactoring.guru/move-field
description: "Problem: A field is used more in another class than in its own class.
Solution: Create a field in a new class and redirect all users of the old field to it."
---

# Move Field

**Canonical:** https://refactoring.guru/move-field

A field is used more in another class than in its own class.

Create a field in a new class and redirect all users of the old field to it.

Often fields are moved as part of the Extract Class technique. Deciding which class to leave the field in can be tough. Here is our rule of thumb: put a field in the same place as the methods that use it (or else where most of these methods are).

This rule will help in other cases when a field is simply located in the wrong place.
