---
slug: change-value-to-reference
title: "Change Value to Reference"
canonical_url: https://refactoring.guru/change-value-to-reference
description: "Problem: So you have many identical instances of a single class that you need to replace with a single object.
Solution: Convert the identical objects to a single reference object."
---

# Change Value to Reference

**Canonical:** https://refactoring.guru/change-value-to-reference

So you have many identical instances of a single class that you need to replace with a single object.

Convert the identical objects to a single reference object.

In many systems, objects can be classified as either values or references.

References: when one real-world object corresponds to only one object in the program. References are usually user/order/product/etc. objects.
