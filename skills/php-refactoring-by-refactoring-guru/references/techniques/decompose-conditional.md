---
slug: decompose-conditional
title: "Decompose Conditional"
canonical_url: https://refactoring.guru/decompose-conditional
description: "Problem: You have a complex conditional (if-then/else or switch).
Solution: Decompose the complicated parts of the conditional into separate methods: the condition, then and else."
---

# Decompose Conditional

**Canonical:** https://refactoring.guru/decompose-conditional

You have a complex conditional (if-then/else or switch).

Decompose the complicated parts of the conditional into separate methods: the condition, then and else.

The longer a piece of code is, the harder it’s to understand. Things become even more hard to understand when the code is filled with conditions:

While you’re busy figuring out what the code in the then block does, you forget what the relevant condition was.

## Examples (from page)

```
if (date.before(SUMMER_START) || date.after(SUMMER_END)) {
  charge = quantity * winterRate + winterServiceCharge;
}
else {
  charge = quantity * summerRate;
}
```

```
if (isSummer(date)) {
  charge = summerCharge(quantity);
}
else {
  charge = winterCharge(quantity);
}
```

```
if (date < SUMMER_START || date > SUMMER_END) 
{
  charge = quantity * winterRate + winterServiceCharge;
}
else 
{
  charge = quantity * summerRate;
}
```

```
if (isSummer(date))
{
  charge = SummerCharge(quantity);
}
else 
{
  charge = WinterCharge(quantity);
}
```

```
if ($date->before(SUMMER_START) || $date->after(SUMMER_END)) {
  $charge = $quantity * $winterRate + $winterServiceCharge;
} else {
  $charge = $quantity * $summerRate;
}
```

```
if (isSummer($date)) {
  $charge = summerCharge($quantity);
} else {
  $charge = winterCharge($quantity);
}
```
