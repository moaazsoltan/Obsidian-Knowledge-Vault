---
tags:
  - csharp/oop
aliases:
  - Access Modifiers
  - Encapsulation
created: 2025-12-12
modified: 2026-04-30 17:38:09
---

# Encapsulation & Access Modifiers

[[OOP_MOC|← OOP]]

---

## Access Modifiers

| Modifier | Accessible from |
|---|---|
| `public` | Everywhere |
| `private` | Declaring class only |
| `protected` | Declaring class + derived classes |
| `internal` | Same assembly (project) only |
| `protected internal` | Same assembly **or** derived classes |
| `private protected` | Declaring class + derived classes in same assembly |
| `file` | Same source file only (C# 11+) |

```cs
public class MyClass
{
    public    int PublicField;
    private   int _privateField;
    protected int ProtectedField;
    internal  int InternalField;
}
```

---

## `internal interface` — Architecture Use Case

```cs
// Internal interface — DI/testing plumbing, NOT part of public API
internal interface IRepository { ... }
```

> Use `internal` when you want an interface for **internal architecture** (DI, swapping implementations, testing) but don't want it exposed to library consumers.

---

## Implicit vs Explicit Interface Implementation

```cs
// Implicit — accessible via class OR interface
public class PercentDiscountStrategy : ISalePricingStrategy
{
    public decimal GetTotal(Sale sale) => 0m;
}
var s = new PercentDiscountStrategy();
s.GetTotal(sale);           // ✅ via class
ISalePricingStrategy i = s;
i.GetTotal(sale);           // ✅ via interface

// Explicit — ONLY accessible via interface cast
public class PercentDiscountStrategy2 : ISalePricingStrategy
{
    decimal ISalePricingStrategy.GetTotal(Sale sale) => 0m;
}
var s2 = new PercentDiscountStrategy2();
// s2.GetTotal(sale);       // ❌ won't compile — hidden
ISalePricingStrategy i2 = s2;
i2.GetTotal(sale);          // ✅
```

> [!tip] Use explicit implementation to **hide** interface members that would clutter the class's public API, or when implementing two interfaces with the same method name.

---

## Property Access Control

```cs
public string Name { get; set; }           // read/write, fully public
public int    Id   { get; private set; }   // read publicly, write only inside class
public byte   Level { get; init; }         // set only during construction/init
```

---

## Related Notes

- [[Classes_Objects|Classes & Objects]]
- [[Interfaces|Interfaces]]
- [[../Basics/Keywords|C# Keywords Reference]]
