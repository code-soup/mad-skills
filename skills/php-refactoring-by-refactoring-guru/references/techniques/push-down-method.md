---
slug: push-down-method
title: "Push Down Method"
canonical_url: https://refactoring.guru/push-down-method
description: "Problem: Is behavior implemented in a superclass used by only one (or a few) subclasses?
Solution: Move this behavior to the subclasses."
---

# Push Down Method

**Canonical:** https://refactoring.guru/push-down-method

Is behavior implemented in a superclass used by only one (or a few) subclasses?

At first a certain method was meant to be universal for all classes but in reality is used in only one subclass. This situation can occur when planned features fail to materialize.

Such situations can also occur after partial extraction (or removal) of functionality from a class hierarchy, leaving a method that’s used in only one subclass.
