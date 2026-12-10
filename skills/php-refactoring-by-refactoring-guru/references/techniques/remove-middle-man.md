---
slug: remove-middle-man
title: "Remove Middle Man"
canonical_url: https://refactoring.guru/remove-middle-man
description: "Problem: A class has too many methods that simply delegate to other objects.
Solution: Delete these methods and force the client to call the end methods directly."
---

# Remove Middle Man

**Canonical:** https://refactoring.guru/remove-middle-man

A class has too many methods that simply delegate to other objects.

Delete these methods and force the client to call the end methods directly.

To describe this technique, we’ll use the terms from Hide Delegate, which are:

Server is the object to which the client has direct access.
