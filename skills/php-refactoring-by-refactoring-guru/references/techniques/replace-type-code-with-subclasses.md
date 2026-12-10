---
slug: replace-type-code-with-subclasses
title: "Replace Type Code with Subclasses"
canonical_url: https://refactoring.guru/replace-type-code-with-subclasses
description: "Problem: You have a coded type that directly affects program behavior (values of this field trigger various code in conditionals).
Solution: Create subclasses for each value of the coded type. Then extract the relevant behaviors from the original class to these subclasses. Replace the control flow code with polymorphism."
---

# Replace Type Code with Subclasses

**Canonical:** https://refactoring.guru/replace-type-code-with-subclasses

What’s type code? Type code occurs when, instead of a separate data type, you have a set of numbers or strings that form a list of allowable values for some entity. Often these specific numbers and strings are given understandable names via constants, which is the reason for why such type code is encountered so much.

You have a coded type that directly affects program behavior (values of this field trigger various code in conditionals).

Create subclasses for each value of the coded type. Then extract the relevant behaviors from the original class to these subclasses. Replace the control flow code with polymorphism.

This refactoring technique is a more complicated twist on Replace Type Code with Class.
