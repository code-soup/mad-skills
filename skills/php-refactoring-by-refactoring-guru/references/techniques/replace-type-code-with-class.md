---
slug: replace-type-code-with-class
title: "Replace Type Code with Class"
canonical_url: https://refactoring.guru/replace-type-code-with-class
description: "Problem: A class has a field that contains type code. The values of this type aren’t used in operator conditions and don’t affect the behavior of the program.
Solution: Create a new class and use its objects instead of the type code values."
---

# Replace Type Code with Class

**Canonical:** https://refactoring.guru/replace-type-code-with-class

What’s type code? Type code occurs when, instead of a separate data type, you have a set of numbers or strings that form a list of allowable values for some entity. Often these specific numbers and strings are given understandable names via constants, which is the reason for why such type code is encountered so much.

A class has a field that contains type code. The values of this type aren’t used in operator conditions and don’t affect the behavior of the program.

Create a new class and use its objects instead of the type code values.

One of the most common reasons for type code is working with databases, when a database has fields in which some complex concept is coded with a number or string.
