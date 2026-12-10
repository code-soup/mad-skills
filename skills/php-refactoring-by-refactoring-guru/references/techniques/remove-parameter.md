---
slug: remove-parameter
title: "Remove Parameter"
canonical_url: https://refactoring.guru/remove-parameter
description: "Problem: A parameter isn’t used in the body of a method.
Solution: Remove the unused parameter."
---

# Remove Parameter

**Canonical:** https://refactoring.guru/remove-parameter

A parameter isn’t used in the body of a method.

Every parameter in a method call forces the programmer reading it to figure out what information is found in this parameter. And if a parameter is entirely unused in the method body, this “noggin scratching” is for naught.

And in any case, additional parameters are extra code that has to be run.
