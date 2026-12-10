---
slug: encapsulate-field
title: "Encapsulate Field"
canonical_url: https://refactoring.guru/encapsulate-field
description: "Problem: You have a public field.
Solution: Make the field private and create access methods for it."
---

# Encapsulate Field

**Canonical:** https://refactoring.guru/encapsulate-field

Make the field private and create access methods for it.

One of the pillars of object-oriented programming is Encapsulation, the ability to conceal object data. Otherwise, all objects would be public and other objects could get and modify the data of your object without any checks and balances! Data is separated from the behaviors associated with this data, modularity of program sections is compromised, and maintenance becomes complicated.

If the data and behavior of a component are closely interrelated and are in the same place in the code, it’s much easier for you to maintain and develop this component.

## Examples (from page)

```
class Person {
  public String name;
}
```

```
class Person {
  private String name;

  public String getName() {
    return name;
  }
  public void setName(String arg) {
    name = arg;
  }
}
```

```
class Person 
{
  public string name;
}
```

```
class Person 
{
  private string name;

  public string Name
  {
    get { return name; }
    set { name = value; }
  }
}
```

```
private $name;

public getName() {
  return $this->name;
}

public setName($arg) {
  $this->name = $arg;
}
```
