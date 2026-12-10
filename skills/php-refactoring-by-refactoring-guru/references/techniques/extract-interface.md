---
slug: extract-interface
title: "Extract Interface"
canonical_url: https://refactoring.guru/extract-interface
description: "Problem: Multiple clients are using the same part of a class interface. Another case: part of the interface in two classes is the same.
Solution: Move this identical portion to its own interface."
---

# Extract Interface

**Canonical:** https://refactoring.guru/extract-interface

Multiple clients are using the same part of a class interface. Another case: part of the interface in two classes is the same.

Move this identical portion to its own interface.

Interfaces are very apropos when classes play special roles in different situations. Use Extract Interface to explicitly indicate which role.

Another convenient case arises when you need to describe the operations that a class performs on its server. If it’s planned to eventually allow use of servers of multiple types, all servers must implement the interface.
