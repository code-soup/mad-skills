---
slug: consolidate-duplicate-conditional-fragments
title: "Consolidate Duplicate Conditional Fragments"
canonical_url: https://refactoring.guru/consolidate-duplicate-conditional-fragments
description: "Problem: Identical code can be found in all branches of a conditional.
Solution: Move the code outside of the conditional."
---

# Consolidate Duplicate Conditional Fragments

**Canonical:** https://refactoring.guru/consolidate-duplicate-conditional-fragments

Identical code can be found in all branches of a conditional.

Move the code outside of the conditional.

Duplicate code is found inside all branches of a conditional, often as the result of evolution of the code within the conditional branches. Team development can be a contributing factor to this.

If the duplicated code is at the beginning of the conditional branches, move the code to a place before the conditional.

## Examples (from page)

```
if (isSpecialDeal()) {
  total = price * 0.95;
  send();
}
else {
  total = price * 0.98;
  send();
}
```

```
if (isSpecialDeal()) {
  total = price * 0.95;
}
else {
  total = price * 0.98;
}
send();
```

```
if (IsSpecialDeal()) 
{
  total = price * 0.95;
  Send();
}
else 
{
  total = price * 0.98;
  Send();
}
```

```
if (IsSpecialDeal())
{
  total = price * 0.95;
}
else
{
  total = price * 0.98;
}
Send();
```

```
if (isSpecialDeal()) {
  $total = $price * 0.95;
  send();
} else {
  $total = $price * 0.98;
  send();
}
```

```
if (isSpecialDeal()) {
  $total = $price * 0.95;
} else {
  $total = $price * 0.98;
}
send();
```
