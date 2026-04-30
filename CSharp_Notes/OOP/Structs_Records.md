---
tags:
  - csharp/oop
aliases:
  - Structs
  - Records
  - Value Types
created: 2025-12-10
modified: 2026-04-30 17:38:09
---

# Structs & Records

[[OOP_MOC|← OOP]]

---

## Quick Comparison

| | `class` | `struct` | `record` | `record struct` |
|---|---|---|---|---|
| Category | Reference type | Value type | Reference type | Value type |
| Equality | Reference | Value (if == overridden) | Value ✅ | Value ✅ |
| Inheritance | ✅ (single class) | ❌ | ✅ (from record) | ❌ |
| Interfaces | ✅ | ✅ | ✅ | ✅ |
| Immutable by default | ❌ | ❌ | ✅ (`init`) | Optional |
| Copy semantics | Reference copy | Full value copy | `with` expression | Full value copy |

---

## Structs

```cs
public struct Age
{
    public DateTime BirthDate { get; set; }
    public int YearsOld       { get; set; }
}

// Structs can implement interfaces
public struct VendorContact : IPerson
{
    public string FirstName { get; set; }
    public string LastName  { get; set; }
    public int    Id        { get; set; }
    public Age    Age       { get; set; }
}
```

> [!warning] Structs are **passed by copy**. Changes inside a method don't persist outside unless you use `ref`.
> Structs **cannot** inherit from another struct.

### Overriding == for Structs

```cs
public struct SPoint
{
    public int X { get; set; }
    public int Y { get; set; }

    public static bool operator ==(SPoint a, SPoint b) => a.X == b.X && a.Y == b.Y;
    public static bool operator !=(SPoint a, SPoint b) => a.X != b.X || a.Y != b.Y;
}
```

---

## Records (C# 9+)

Best for **immutable data objects** — DTO, microservice payloads, service-layer data.

```cs
// Positional record — compact syntax
public record RPoint(int X, int Y);

// Full record with init-only properties
public record Customer : IPerson
{
    public string FirstName { get; set; }
    public string LastName  { get; set; }
    public int    Id        { get; set; }
    public Age    Age       { get; set; }
}

// Inheritance
public record PremiereCustomer : Customer
{
    public byte CustomerLevel { get; init; }
}
```

### `with` Expression (non-destructive mutation)

```cs
var pc2 = pc with { CustomerLevel = 2, LastName = "Two" };
```

---

## Record Structs (C# 10+)

```cs
public record struct Order
{
    public int      OrderId   { get; set; }
    public DateOnly OrderDate { get; set; }
}
```

---

## Passing by Reference

```cs
// Force a reference to a struct (normally value-copy)
void ModifyAge(ref Age age)
{
    age.YearsOld = 30;
}

Age a = new Age();
ModifyAge(ref a); // changes persist
```

---

## Related Notes

- [[Classes_Objects|Classes & Objects]]
- [[Inheritance|Inheritance & Abstract Classes]]
- [[../Basics/Variables_Types|Variables & Types]]
