---
tags:
  - csharp/delegates
aliases:
  - Lambdas
  - Anonymous Functions
  - Anonymous Types
created: 2026-01-24
modified: 2026-04-30 17:38:09
---

# Lambdas & Anonymous Types

[[Functions_Delegates_MOC|← Functions & Delegates]]

---

## Lambda Syntax

```cs
// Expression lambda — single expression, return is implicit
var getLen = (string s) => s.Length;

// Statement lambda — multi-line, explicit return
var process = (string s) =>
{
    Console.WriteLine(s);
    return s.Length;
};

// No params
var greet = () => Console.WriteLine("Hello!");

// Calling them
greet();
int len = getLen("Hello");
```

---

## Lambdas with Delegates

```cs
// Lambda assigned to Action
Action<string> log = s => Console.WriteLine(s);

// Lambda assigned to Func
Func<int, int, int> add = (a, b) => a + b;

// Passing lambda inline
PassMeWork(s => Console.WriteLine(s));

static void PassMeWork(Action<string> work) => work("Delegates!");
```

---

## Lambdas in LINQ

```cs
var largeNumbers = numbers.Where(n => n > 10);
var names        = employees.Where(e => e.Id > 2).Select(e => e.FirstName);
```

---

## Closures

A lambda can **capture** variables from its enclosing scope:

```cs
int multiplier = 3;
Func<int, int> triple = x => x * multiplier; // captures 'multiplier'

Console.WriteLine(triple(5)); // 15
multiplier = 10;
Console.WriteLine(triple(5)); // 50 — captures the variable, not the value!
```

> [!warning] Lambdas capture the **variable**, not its value at the time of capture. Mutations after capture affect the lambda's result.

---

## Anonymous Types

A quick, compiler-generated object with read-only properties — no class definition needed.

```cs
// Create on the fly
var person = new { FirstName = "Ada", LastName = "Lovelace" };
Console.WriteLine(person.FirstName);

// Common in LINQ projections
var projected = employees
    .Where(e => e.Id > 2)
    .Select(e => new { e.FirstName, e.LastName }); // anonymous type
```

> [!info] Anonymous types are **read-only** and **cannot be returned** from methods (use a named type or tuple instead).

---

## Related Notes

- [[Delegates_Actions_Funcs|Delegates, Actions & Funcs]]
- [[../LINQ_Functional/LINQ|LINQ]]
