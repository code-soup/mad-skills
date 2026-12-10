---
slug: remove-control-flag
title: "Remove Control Flag"
canonical_url: https://refactoring.guru/remove-control-flag
description: "Problem: You have a boolean variable that acts as a control flag for multiple boolean expressions.
Solution: Instead of the variable, use break, continue and return."
---

# Remove Control Flag

**Canonical:** https://refactoring.guru/remove-control-flag

You have a boolean variable that acts as a control flag for multiple boolean expressions.

Instead of the variable, use break, continue and return.

Control flags date back to the days of yore, when “proper” programmers always had one entry point for their functions (the function declaration line) and one exit point (at the very end of the function).

In modern programming languages this style tic is obsolete, since we have special operators for modifying the control flow in loops and other complex constructions:
