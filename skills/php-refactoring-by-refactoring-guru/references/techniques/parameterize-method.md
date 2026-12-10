---
slug: parameterize-method
title: "Parameterize Method"
canonical_url: https://refactoring.guru/parameterize-method
description: "Problem: Multiple methods perform similar actions that are different only in their internal values, numbers or operations.
Solution: Combine these methods by using a parameter that will pass the necessary special value."
---

# Parameterize Method

**Canonical:** https://refactoring.guru/parameterize-method

Multiple methods perform similar actions that are different only in their internal values, numbers or operations.

Combine these methods by using a parameter that will pass the necessary special value.

If you have similar methods, you probably have duplicate code, with all the consequences that this entails.

What’s more, if you need to add yet another version of this functionality, you will have to create yet another method. Instead, you could simply run the existing method with a different parameter.
