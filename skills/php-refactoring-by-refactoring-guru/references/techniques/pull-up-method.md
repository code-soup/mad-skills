---
slug: pull-up-method
title: "Pull Up Method"
canonical_url: https://refactoring.guru/pull-up-method
description: "Problem: Your subclasses have methods that perform similar work.
Solution: Make the methods identical and then move them to the relevant superclass."
---

# Pull Up Method

**Canonical:** https://refactoring.guru/pull-up-method

Your subclasses have methods that perform similar work.

Make the methods identical and then move them to the relevant superclass.

Subclasses grew and developed independently of one another, causing identical (or nearly identical) fields and methods.

Gets rid of duplicate code. If you need to make changes to a method, it’s better to do so in a single place than have to search for all duplicates of the method in subclasses.
