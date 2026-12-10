---
slug: hide-delegate
title: "Hide Delegate"
canonical_url: https://refactoring.guru/hide-delegate
description: "Problem: The client gets object B from a field or method of object А. Then the client calls a method of object B.
Solution: Create a new method in class A that delegates the call to object B. Now the client doesn’t know about, or depend on, class B."
---

# Hide Delegate

**Canonical:** https://refactoring.guru/hide-delegate

The client gets object B from a field or method of object А. Then the client calls a method of object B.

Create a new method in class A that delegates the call to object B. Now the client doesn’t know about, or depend on, class B.

To start with, let’s look at terminology:

Server is the object to which the client has direct access.
