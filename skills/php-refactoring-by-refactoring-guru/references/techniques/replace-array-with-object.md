---
slug: replace-array-with-object
title: "Replace Array with Object"
canonical_url: https://refactoring.guru/replace-array-with-object
description: "Problem: You have an array that contains various types of data.
Solution: Replace the array with an object that will have separate fields for each element."
---

# Replace Array with Object

**Canonical:** https://refactoring.guru/replace-array-with-object

This refactoring technique is a special case of Replace Data Value with Object.

You have an array that contains various types of data.

Replace the array with an object that will have separate fields for each element.

Arrays are an excellent tool for storing data and collections of a single type. But if you use an array like post office boxes, storing the username in box 1 and the user’s address in box 14, you will someday be very unhappy that you did. This approach leads to catastrophic failures when somebody puts something in the wrong “box” and also requires your time for figuring out which data is stored where.

## Examples (from page)

```
String[] row = new String[2];
row[0] = "Liverpool";
row[1] = "15";
```

```
Performance row = new Performance();
row.setName("Liverpool");
row.setWins("15");
```

```
string[] row = new string[2];
row[0] = "Liverpool";
row[1] = "15";
```

```
Performance row = new Performance();
row.SetName("Liverpool");
row.SetWins("15");
```

```
$row = [];
$row[0] = "Liverpool";
$row[1] = 15;
```

```
$row = new Performance;
$row->setName("Liverpool");
$row->setWins(15);
```
