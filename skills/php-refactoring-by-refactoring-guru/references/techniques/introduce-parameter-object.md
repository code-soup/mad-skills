---
slug: introduce-parameter-object
title: "Introduce Parameter Object"
canonical_url: https://refactoring.guru/introduce-parameter-object
description: "Problem: Your methods contain a repeating group of parameters.
Solution: Replace these parameters with an object."
---

# Introduce Parameter Object

**Canonical:** https://refactoring.guru/introduce-parameter-object

Your methods contain a repeating group of parameters.

Identical groups of parameters are often encountered in multiple methods. This causes code duplication of both the parameters themselves and of related operations. By consolidating parameters in a single class, you can also move the methods for handling this data there as well, freeing the other methods from this code.

More readable code. Instead of a hodgepodge of parameters, you see a single object with a comprehensible name.
