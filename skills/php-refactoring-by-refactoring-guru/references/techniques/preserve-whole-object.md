---
slug: preserve-whole-object
title: "Preserve Whole Object"
canonical_url: https://refactoring.guru/preserve-whole-object
description: "Problem: You get several values from an object and then pass them as parameters to a method.
Solution: Instead, try passing the whole object."
---

# Preserve Whole Object

**Canonical:** https://refactoring.guru/preserve-whole-object

You get several values from an object and then pass them as parameters to a method.

The problem is that each time before your method is called, the methods of the future parameter object must be called. If these methods or the quantity of data obtained for the method are changed, you will need to carefully find a dozen such places in the program and implement these changes in each of them.

After you apply this refactoring technique, the code for getting all necessary data will be stored in one place—the method itself.

## Examples (from page)

```
int low = daysTempRange.getLow();
int high = daysTempRange.getHigh();
boolean withinPlan = plan.withinRange(low, high);
```

```
boolean withinPlan = plan.withinRange(daysTempRange);
```

```
int low = daysTempRange.GetLow();
int high = daysTempRange.GetHigh();
bool withinPlan = plan.WithinRange(low, high);
```

```
bool withinPlan = plan.WithinRange(daysTempRange);
```

```
$low = $daysTempRange->getLow();
$high = $daysTempRange->getHigh();
$withinPlan = $plan->withinRange($low, $high);
```

```
$withinPlan = $plan->withinRange($daysTempRange);
```
