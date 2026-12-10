---
slug: inline-temp
title: "Inline Temp"
canonical_url: https://refactoring.guru/inline-temp
description: "Problem: You have a temporary variable that’s assigned the result of a simple expression and nothing more.
Solution: Replace the references to the variable with the expression itself."
---

# Inline Temp

**Canonical:** https://refactoring.guru/inline-temp

You have a temporary variable that’s assigned the result of a simple expression and nothing more.

Replace the references to the variable with the expression itself.

Inline local variables are almost always used as part of Replace Temp with Query or to pave the way for Extract Method.

Find all places that use the variable. Instead of the variable, use the expression that had been assigned to it.

## Examples (from page)

```
boolean hasDiscount(Order order) {
  double basePrice = order.basePrice();
  return basePrice > 1000;
}
```

```
boolean hasDiscount(Order order) {
  return order.basePrice() > 1000;
}
```

```
bool HasDiscount(Order order)
{
  double basePrice = order.BasePrice();
  return basePrice > 1000;
}
```

```
bool HasDiscount(Order order)
{
  return order.BasePrice() > 1000;
}
```

```
$basePrice = $anOrder->basePrice();
return $basePrice > 1000;
```

```
return $anOrder->basePrice() > 1000;
```
