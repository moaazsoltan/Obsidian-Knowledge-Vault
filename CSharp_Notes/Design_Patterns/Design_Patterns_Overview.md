---
tags:
  - csharp/patterns
aliases:
  - Design Patterns Overview
  - GoF Patterns
created: 2026-04-30
modified: 2026-04-30 17:38:09
---

# Design Patterns Overview

[[Design_Patterns_MOC|← Design Patterns]]

---

## What Is a Design Pattern?

> A **design pattern** is a named, reusable solution to a recurring design problem — not code you copy, but a structure you apply when the situation calls for it.

---

## Patterns in This Vault

| Pattern | Category | The Problem It Solves |
|---|---|---|
| [[Observer_Pattern\|Observer]] | Behavioural | "Notify other objects when something happens, without tight coupling" |
| [[Builder_Pattern\|Builder]] | Creational | "Construct a complex object step by step, avoiding huge constructors" |
| [[Iterator_Pattern\|Iterator]] | Behavioural | "Walk through a collection without exposing its internal structure" |

---

## Quick Mental Models

### Observer
Publisher raises an event → zero or more subscribers react.
```cs
sensor.TemperatureChanged += display.UpdateScreen; // subscribe
sensor.TemperatureChanged += fan.UpdateFan;
sensor.ReadNewTemp(20f); // both notified
```

### Builder
Each method configures one piece, returns `this`, chain ends with `Build()`.
```cs
var pizza = new Pizza.Builder()
    .Size("Large")
    .ExtraCheese()
    .AddTopping("Mushrooms")
    .Build();
```

### Iterator
`foreach` works because the type implements `IEnumerable<T>` / `IEnumerator<T>`.
```cs
foreach (var item in myCustomCollection) { ... }
```

---

## GoF Category Summary

| Category | Patterns | Focus |
|---|---|---|
| **Creational** | Builder, Factory, Singleton | How objects are created |
| **Structural** | Adapter, Decorator, Facade | How objects are composed |
| **Behavioural** | Observer, Iterator, Strategy, Command | How objects communicate |

> [!info] This vault covers the patterns most relevant to the C# bootcamp curriculum. The GoF catalogue has 23 patterns total.

---

## Related Notes

- [[Observer_Pattern|Observer Pattern]]
- [[Builder_Pattern|Builder Pattern]]
- [[Iterator_Pattern|Iterator Pattern]]
