---
slug: hide-method
title: "Hide Method"
canonical_url: https://refactoring.guru/hide-method
description: "Problem: A method isn’t used by other classes or is used only inside its own class hierarchy.
Solution: Make the method private or protected."
---

# Hide Method

**Canonical:** https://refactoring.guru/hide-method

A method isn’t used by other classes or is used only inside its own class hierarchy.

Quite often, the need to hide methods for getting and setting values is due to development of a richer interface that provides additional behavior, especially if you started with a class that added little beyond mere data encapsulation.

As new behavior is built into the class, you may find that public getter and setter methods are no longer necessary and can be hidden. If you make getter or setter methods private and apply direct access to variables, you can delete the method.
