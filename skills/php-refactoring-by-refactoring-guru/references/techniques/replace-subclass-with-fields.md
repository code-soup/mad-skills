---
slug: replace-subclass-with-fields
title: "Replace Subclass with Fields"
canonical_url: https://refactoring.guru/replace-subclass-with-fields
description: "Problem: You have subclasses differing only in their (constant-returning) methods.
Solution: Replace the methods with fields in the parent class and delete the subclasses."
---

# Replace Subclass with Fields

**Canonical:** https://refactoring.guru/replace-subclass-with-fields

You have subclasses differing only in their (constant-returning) methods.

Replace the methods with fields in the parent class and delete the subclasses.

Sometimes refactoring is just the ticket for avoiding type code.

In one such case, a hierarchy of subclasses may be different only in the values returned by particular methods. These methods aren’t even the result of computation, but are strictly set out in the methods themselves or in the fields returned by the methods. To simplify the class architecture, this hierarchy can be compressed into a single class containing one or several fields with the necessary values, based on the situation.
