---
slug: replace-constructor-with-factory-method
title: "Replace Constructor with Factory Method"
canonical_url: https://refactoring.guru/replace-constructor-with-factory-method
description: "Problem: You have a complex constructor that does something more than just setting parameter values in object fields.
Solution: Create a factory method and use it to replace constructor calls."
---

# Replace Constructor with Factory Method

**Canonical:** https://refactoring.guru/replace-constructor-with-factory-method

You have a complex constructor that does something more than just setting parameter values in object fields.

Create a factory method and use it to replace constructor calls.

The most obvious reason for using this refactoring technique is related to Replace Type Code with Subclasses.

You have code in which a object was previously created and the value of the coded type was passed to it. After use of the refactoring method, several subclasses have appeared and from them you need to create objects depending on the value of the coded type. Changing the original constructor to make it return subclass objects is impossible, so instead we create a static factory method that will return objects of the necessary classes, after which it replaces all calls to the original constructor.

## Examples (from page)

```
class Employee {
  Employee(int type) {
    this.type = type;
  }
  // ...
}
```

```
class Employee {
  static Employee create(int type) {
    employee = new Employee(type);
    // do some heavy lifting.
    return employee;
  }
  // ...
}
```

```
public class Employee 
{
  public Employee(int type) 
  {
    this.type = type;
  }
  // ...
}
```

```
public class Employee
{
  public static Employee Create(int type)
  {
    employee = new Employee(type);
    // Do some heavy lifting.
    return employee;
  }
  // ...
}
```

```
class Employee {
  // ...
  public function __construct($type) {
   $this->type = $type;
  }
  // ...
}
```

```
class Employee {
  // ...
  static public function create($type) {
    $employee = new Employee($type);
    // do some heavy lifting.
    return $employee;
  }
  // ...
}
```
