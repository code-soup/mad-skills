---
slug: duplicate-observed-data
title: "Duplicate Observed Data"
canonical_url: https://refactoring.guru/duplicate-observed-data
description: "Problem: Is domain data stored in classes responsible for the GUI?
Solution: Then it’s a good idea to separate the data into separate classes, ensuring connection and synchronization between the domain class and the GUI."
---

# Duplicate Observed Data

**Canonical:** https://refactoring.guru/duplicate-observed-data

Is domain data stored in classes responsible for the GUI?

Then it’s a good idea to separate the data into separate classes, ensuring connection and synchronization between the domain class and the GUI.

You want to have multiple interface views for the same data (for example, you have both a desktop app and a mobile app). If you fail to separate the GUI from the domain, you will have a very hard time avoiding code duplication and a large number of mistakes.

You split responsibility between business logic classes and presentation classes (cf. the Single Responsibility Principle), which makes your program more readable and understandable.
