---
slug: push-down-field
title: "Push Down Field"
canonical_url: https://refactoring.guru/push-down-field
description: "Problem: Is a field used only in a few subclasses?
Solution: Move the field to these subclasses."
---

# Push Down Field

**Canonical:** https://refactoring.guru/push-down-field

Is a field used only in a few subclasses?

Although it was planned to use a field universally for all classes, in reality the field is used only in some subclasses. This situation can occur when planned features fail to pan out, for example.

This can also occur due to extraction (or removal) of part of the functionality of class hierarchies.
