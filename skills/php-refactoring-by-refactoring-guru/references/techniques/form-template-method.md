---
slug: form-template-method
title: "Form Template Method"
canonical_url: https://refactoring.guru/form-template-method
description: "Problem: Your subclasses implement algorithms that contain similar steps in the same order.
Solution: Move the algorithm structure and identical steps to a superclass, and leave implementation of the different steps in the subclasses."
---

# Form Template Method

**Canonical:** https://refactoring.guru/form-template-method

Your subclasses implement algorithms that contain similar steps in the same order.

Move the algorithm structure and identical steps to a superclass, and leave implementation of the different steps in the subclasses.

Subclasses are developed in parallel, sometimes by different people, which leads to code duplication, errors, and difficulties in code maintenance, since each change must be made in all subclasses.

Code duplication doesn’t always refer to cases of simple copy/paste. Often duplication occurs at a higher level, such as when you have a method for sorting numbers and a method for sorting object collections that are differentiated only by the comparison of elements. Creating a template method eliminates this duplication by merging the shared algorithm steps in a superclass and leaving just the differences in the subclasses.
