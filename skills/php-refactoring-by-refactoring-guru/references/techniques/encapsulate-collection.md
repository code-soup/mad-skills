---
slug: encapsulate-collection
title: "Encapsulate Collection"
canonical_url: https://refactoring.guru/encapsulate-collection
description: "Problem: A class contains a collection field and a simple getter and setter for working with the collection.
Solution: Make the getter-returned value read-only and create methods for adding/deleting elements of the collection."
---

# Encapsulate Collection

**Canonical:** https://refactoring.guru/encapsulate-collection

A class contains a collection field and a simple getter and setter for working with the collection.

Make the getter-returned value read-only and create methods for adding/deleting elements of the collection.

A class contains a field that contains a collection of objects. This collection could be an array, list, set or vector. A normal getter and setter have been created for working with the collection.

But the collections should be used by a protocol that’s a bit different from the one used by other data types. The getter method shouldn’t return the collection object itself, since this would let clients change collection contents without the knowledge of the owner class. In addition, this would show too much of the internal structures of the object data to clients. The method for getting collection elements should return a value that doesn’t allow changing the collection or disclose excessive data about its structure.
