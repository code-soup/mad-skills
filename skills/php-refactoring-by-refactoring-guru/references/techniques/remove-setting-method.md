---
slug: remove-setting-method
title: "Remove Setting Method"
canonical_url: https://refactoring.guru/remove-setting-method
description: "Problem: The value of a field should be set only when it’s created, and not change at any time after that.
Solution: So remove methods that set the field’s value."
---

# Remove Setting Method

**Canonical:** https://refactoring.guru/remove-setting-method

The value of a field should be set only when it’s created, and not change at any time after that.

So remove methods that set the field’s value.

You want to prevent any changes to the value of a field.

The value of a field should be changeable only in the constructor. If the constructor doesn’t contain a parameter for setting the value, add one.
