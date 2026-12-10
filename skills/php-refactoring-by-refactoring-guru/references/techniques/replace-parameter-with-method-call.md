---
slug: replace-parameter-with-method-call
title: "Replace Parameter with Method Call"
canonical_url: https://refactoring.guru/replace-parameter-with-method-call
description: "Problem: Calling a query method and passing its results as the parameters of another method, while that method could call the query directly.
Solution: Instead of passing the value through a parameter, try placing a query call inside the method body."
---

# Replace Parameter with Method Call

**Canonical:** https://refactoring.guru/replace-parameter-with-method-call

Calling a query method and passing its results as the parameters of another method, while that method could call the query directly.

Instead of passing the value through a parameter, try placing a query call inside the method body.

A long list of parameters is hard to understand. In addition, calls to such methods often resemble a series of cascades, with winding and exhilarating value calculations that are hard to navigate yet have to be passed to the method. So if a parameter value can be calculated with the help of a method, do this inside the method itself and get rid of the parameter.

Make sure that the value-getting code doesn’t use parameters from the current method, since they’ll be unavailable from inside another method. If so, moving the code isn’t possible.

## Examples (from page)

```
int basePrice = quantity * itemPrice;
double seasonDiscount = this.getSeasonalDiscount();
double fees = this.getFees();
double finalPrice = discountedPrice(basePrice, seasonDiscount, fees);
```

```
int basePrice = quantity * itemPrice;
double finalPrice = discountedPrice(basePrice);
```

```
int basePrice = quantity * itemPrice;
double seasonDiscount = this.GetSeasonalDiscount();
double fees = this.GetFees();
double finalPrice = DiscountedPrice(basePrice, seasonDiscount, fees);
```

```
int basePrice = quantity * itemPrice;
double finalPrice = DiscountedPrice(basePrice);
```

```
$basePrice = $this->quantity * $this->itemPrice;
$seasonDiscount = $this->getSeasonalDiscount();
$fees = $this->getFees();
$finalPrice = $this->discountedPrice($basePrice, $seasonDiscount, $fees);
```

```
$basePrice = $this->quantity * $this->itemPrice;
$finalPrice = $this->discountedPrice($basePrice);
```
