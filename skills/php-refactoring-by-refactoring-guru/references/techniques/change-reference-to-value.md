---
slug: change-reference-to-value
title: "Change Reference to Value"
canonical_url: https://refactoring.guru/change-reference-to-value
description: "Problem: You have a reference object that’s too small and infrequently changed to justify managing its life cycle.
Solution: Turn it into a value object."
---

# Change Reference to Value

**Canonical:** https://refactoring.guru/change-reference-to-value

You have a reference object that’s too small and infrequently changed to justify managing its life cycle.

Inspiration to switch from a reference to a value may come from the inconvenience of working with the reference. References require management on your part:

They always require requesting the necessary object from storage.
