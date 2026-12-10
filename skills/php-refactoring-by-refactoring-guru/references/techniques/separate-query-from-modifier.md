---
slug: separate-query-from-modifier
title: "Separate Query from Modifier"
canonical_url: https://refactoring.guru/separate-query-from-modifier
description: "Problem: Do you have a method that returns a value but also changes something inside an object?
Solution: Split the method into two separate methods. As you would expect, one of them should return the value and the other one modifies the object."
---

# Separate Query from Modifier

**Canonical:** https://refactoring.guru/separate-query-from-modifier

Do you have a method that returns a value but also changes something inside an object?

Split the method into two separate methods. As you would expect, one of them should return the value and the other one modifies the object.

This factoring technique implements Command and Query Responsibility Segregation. This principle tells us to separate code responsible for getting data from code that changes something inside an object.

Code for getting data is named a query. Code for changing things in the visible state of an object is named a modifier. When a query and modifier are combined, you don’t have a way to get data without making changes to its condition. In other words, you ask a question and can change the answer even as it’s being received. This problem becomes even more severe when the person calling the query may not know about the method’s “side effects”, which often leads to runtime errors.
