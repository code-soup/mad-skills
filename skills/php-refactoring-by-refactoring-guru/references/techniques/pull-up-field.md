---
slug: pull-up-field
title: "Pull Up Field"
canonical_url: https://refactoring.guru/pull-up-field
description: "Problem: Two classes have the same field.
Solution: Remove the field from subclasses and move it to the superclass."
---

# Pull Up Field

**Canonical:** https://refactoring.guru/pull-up-field

Remove the field from subclasses and move it to the superclass.

Subclasses grew and developed separately, causing identical (or nearly identical) fields and methods to appear.

Eliminates duplication of fields in subclasses.
