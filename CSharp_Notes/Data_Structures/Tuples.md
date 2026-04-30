---
tags:
  - csharp/data
aliases:
  - Tuples
  - ValueTuple
  - Deconstruction
created: 2026-04-30
modified: 2026-04-30 17:38:09
---

# Tuples

[[Data_Structures_MOC|← Data Structures]]

---

## What Is a Tuple?

> A **tuple** is a lightweight, ordered group of values with no class definition required. In C#, tuples are **value types** (`ValueTuple`) — they live on the stack and are copied by value.

---

## Syntax

```cs
// Unnamed tuple
var point = (10, 20);
Console.WriteLine(point.Item1); // 10
Console.WriteLine(point.Item2); // 20

// Named tuple — prefer this
var person = (Name: "Ada", Age: 35);
Console.WriteLine(person.Name); // Ada
Console.WriteLine(person.Age);  // 35
```

---

## As Return Types

The most common use: returning multiple values from a method without an `out` parameter or wrapper class.

```cs
static (int sum, int product) PlusTimes(int a, int b)
    => (a + b, a * b);

var result = PlusTimes(6, 12);
Console.WriteLine($"Sum: {result.sum}, Product: {result.product}");
```

---

## Deconstruction

Unpack a tuple directly into variables:

```cs
var (name, age) = GetPerson();        // deconstruct into named vars
(string n, int a) = GetPerson();      // explicit types
(var first, _, var third) = GetThree(); // discard middle with _
```

Deconstruction also works on types that define a `Deconstruct` method:

```cs
public class Point
{
    public int X { get; }
    public int Y { get; }

    public void Deconstruct(out int x, out int y) => (x, y) = (X, Y);
}

var p = new Point(3, 7);
var (x, y) = p; // calls Deconstruct
```

---

## Tuple Equality

```cs
var a = (1, "hello");
var b = (1, "hello");
Console.WriteLine(a == b); // true — value equality
```

---

## When to Use vs When Not To

| Use tuples when | Use a named class/record when |
|---|---|
| Short-lived, internal return values | Returned from public APIs |
| 2–3 fields, obvious meaning | More than 3 fields |
| Quick grouping inside a method | Type needs methods or documentation |

---

## Related Notes

- [[../Functions_Delegates/Functions|Functions & Parameters — tuples as return values]]
- [[../OOP/Structs_Records|Structs & Records — named, immutable data types]]
- [[Collections|Collections — List, Dictionary, etc.]]
