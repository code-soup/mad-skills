---
slug: replace-type-code-with-state-strategy
title: "Replace Type Code with State/Strategy"
canonical_url: https://refactoring.guru/replace-type-code-with-state-strategy
description: "Problem: You have a coded type that affects behavior but you can’t use subclasses to get rid of it.
Solution: Replace type code with a state object. If it’s necessary to replace a field value with type code, another state object is “plugged in”."
---

# Replace Type Code with State/Strategy

**Canonical:** https://refactoring.guru/replace-type-code-with-state-strategy

What’s type code? Type code occurs when, instead of a separate data type, you have a set of numbers or strings that form a list of allowable values for some entity. Often these specific numbers and strings are given understandable names via constants, which is the reason for why such type code is encountered so much.

You have a coded type that affects behavior but you can’t use subclasses to get rid of it.

Replace type code with a state object. If it’s necessary to replace a field value with type code, another state object is “plugged in”.

You have type code and it affects the behavior of a class, therefore we can’t use Replace Type Code with Class.
