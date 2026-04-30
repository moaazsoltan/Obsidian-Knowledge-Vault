---
tags:
  - csharp/basics
  - csharp/oop
aliases:
  - Access Modifiers
  - Visibility
created: 2025-12-12
modified: 2026-04-30 17:38:09
---

# Access Modifiers

[[Basics_MOC|← Basics]]

> Full detail (including implicit vs explicit interface implementation) is in [[../OOP/Encapsulation|Encapsulation & Access Modifiers]].

---

## Quick Reference

| Modifier | Accessible from |
|---|---|
| `public` | Everywhere |
| `private` | Declaring type only |
| `protected` | Declaring type + derived types |
| `internal` | Same assembly only |
| `protected internal` | Same assembly **or** derived types |
| `private protected` | Same assembly **and** derived types |
| `file` | Same source file (C# 11+) |

---

## Defaults

| Type | Default access |
|---|---|
| Class member | `private` |
| Top-level type | `internal` |
| Interface member | `public` |
| Enum member | `public` |

---

## Related Notes

- [[../OOP/Encapsulation|Encapsulation & Access Modifiers — full detail]]
- [[../OOP/Interfaces|Interfaces — explicit implementation]]
