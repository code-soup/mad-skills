---
slug: collapse-hierarchy
title: "Collapse Hierarchy"
canonical_url: https://refactoring.guru/collapse-hierarchy
description: "Problem: You have a class hierarchy in which a subclass is practically the same as its superclass.
Solution: Merge the subclass and superclass."
---

# Collapse Hierarchy

**Canonical:** https://refactoring.guru/collapse-hierarchy

You have a class hierarchy in which a subclass is practically the same as its superclass.

Your program has grown over time and a subclass and superclass have become practically the same. A feature was removed from a subclass, a method was moved to the superclass... and now you have two look-alike classes.

Program complexity is reduced. Fewer classes mean fewer things to keep straight in your head and fewer breakable moving parts to worry about during future code changes.
