---
slug: introduce-local-extension
title: "Introduce Local Extension"
canonical_url: https://refactoring.guru/introduce-local-extension
description: "Problem: A utility class doesn’t contain some methods that you need. But you can’t add these methods to the class.
Solution: Create a new class containing the methods and make it either the child or wrapper of the utility class."
---

# Introduce Local Extension

**Canonical:** https://refactoring.guru/introduce-local-extension

A utility class doesn’t contain some methods that you need. But you can’t add these methods to the class.

Create a new class containing the methods and make it either the child or wrapper of the utility class.

The class that you’re using doesn’t have the methods that you need. What’s worse, you can’t add these methods (because the classes are in a third-party library, for example). There are two ways out:

Create a subclass from the relevant class, containing the methods and inheriting everything else from the parent class. This way is easier but is sometimes blocked by the utility class itself (due to final).
