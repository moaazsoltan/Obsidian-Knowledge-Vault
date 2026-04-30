---
tags:
  - csharp/basics
aliases:
  - Pattern Matching
  - switch expression
  - is pattern
created: 2026-02-17
modified: 2026-04-30 17:38:09
---

# Pattern Matching

[[Basics_MOC|← Basics]]

> C# has progressively expanded pattern matching since C# 7. It makes type-testing and conditional logic more expressive and less error-prone than chains of `if`/`else`.

---

## Declaration Pattern (C# 7)

Test type **and** bind to a variable in one step.

```cs
// Old way
if (obj is Employee)
{
    var emp = (Employee)obj;
    Console.WriteLine(emp.FirstName);
}

// Pattern variable (declaration pattern)
if (obj is Employee emp)
{
    Console.WriteLine(emp.FirstName); // emp is scoped here, already cast
}
```

---

## Type Pattern in switch (C# 7)

```cs
static string Describe(object shape) => shape switch
{
    Circle    c  => $"Circle r={c.Radius}",
    Rectangle r  => $"Rect {r.Width}×{r.Height}",
    null         => "null",
    _            => "unknown shape"
};
```

---

## Property Pattern (C# 8)

Match on the **value of properties**, not just the type.

```cs
// In a switch expression
static bool IsWeekendNightShift(DateTime d) => d switch
{
    { Hour: >= 20, DayOfWeek: DayOfWeek.Friday or DayOfWeek.Saturday } => true,
    _ => false
};

// Nested property patterns
static string ClassifyOrder(Order o) => o switch
{
    { Customer.IsVip: true, Total: > 500 } => "VIP large order",
    { Total: > 1000 }                      => "Large order",
    { Total: < 10 }                        => "Micro order",
    _                                      => "Standard"
};
```

---

## Relational Pattern (C# 9)

Use comparison operators directly in patterns.

```cs
static string Classify(int score) => score switch
{
    >= 90          => "A",
    >= 75 and < 90 => "B",
    >= 60 and < 75 => "C",
    _              => "F"
};
```

---

## Logical Patterns: and / or / not (C# 9)

```cs
// and — both conditions must match
{ Total: > 100 and < 1000 }

// or — either condition matches
DayOfWeek.Saturday or DayOfWeek.Sunday

// not — negation
not null
not DayOfWeek.Monday
```

---

## Positional Pattern (C# 8)

Works with types that have a `Deconstruct` method (records, tuples).

```cs
public record Point(int X, int Y);

static string Quadrant(Point p) => p switch
{
    ( > 0,  > 0) => "I",
    ( < 0,  > 0) => "II",
    ( < 0,  < 0) => "III",
    ( > 0,  < 0) => "IV",
    _             => "On axis"
};
```

---

## Guard Clauses (when)

Add extra conditions that aren't part of the pattern itself.

```cs
var result = person switch
{
    ShiftWorker sw when sw.StartDate.Year > 2020 => $"Recent: {sw.FirstName}",
    ShiftWorker sw                               => $"Veteran: {sw.FirstName}",
    Manager mgr                                  => $"Manager: {mgr.NumberOfDirectReports} reports",
    _                                            => string.Empty
};
```

---

## List Pattern (C# 11)

Match against the contents of an array or list.

```cs
int[] nums = { 1, 2, 3 };

bool match = nums switch
{
    [1, 2, 3]       => true,   // exact match
    [1, ..]         => true,   // starts with 1
    [.., 3]         => true,   // ends with 3
    [var a, var b]  => false,  // exactly 2 elements
    _               => false
};
```

---

## is with not null

```cs
// Common null check — cleaner than != null
if (name is not null)
    Console.WriteLine(name.Length);

// In switch
string result = value switch
{
    not null => value.ToUpper(),
    _        => "was null"
};
```

---

## Related Notes

- [[Control_Flow|Control Flow — if/else, classic switch]]
- [[../OOP/Structs_Records|Records — positional deconstruct]]
- [[../OOP/Interfaces|Interfaces — is/as]]
