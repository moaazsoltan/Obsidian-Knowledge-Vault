---
tags:
  - csharp/memory
aliases:
  - Stack
  - Heap
  - Boxing
  - Value Types
  - Reference Types
created: 2026-04-30
modified: 2026-04-30 17:38:09
---

# References, Copies & Stack vs Heap

[[Memory_Performance_MOC|← Memory & Performance]]

---

## Stack vs Heap

| | Stack | Heap |
|---|---|---|
| Stores | Value types, method frames, references | Reference type objects |
| Allocation | Automatic (push/pop) | CLR allocator |
| Cleanup | Automatic (scope exit) | Garbage Collector |
| Speed | Very fast | Slower (GC involved) |

```cs
int x = 5;             // value lives on the stack
Employee emp = new Employee(); // reference on stack, object on heap
```

---

## Value Types vs Reference Types

| Category | Examples | Copy behaviour |
|---|---|---|
| Value types | `int`, `bool`, `double`, `struct`, `enum` | Copied by value — changes don't affect original |
| Reference types | `class`, `string`, `array`, `delegate` | Copied by reference — both variables point to same object |

```cs
// Value type — independent copies
int a = 5;
int b = a;
b = 10;
Console.WriteLine(a); // 5 — unaffected

// Reference type — shared object
var list1 = new List<int> { 1, 2, 3 };
var list2 = list1;    // same object
list2.Add(4);
Console.WriteLine(list1.Count); // 4 — list1 sees the change
```

---

## Boxing & Unboxing (Avoid)

Boxing converts a value type to `object` — this allocates a new heap object.

```cs
int x = 42;
object boxed = x;      // ❌ boxing — heap allocation
int y = (int)boxed;    // ❌ unboxing — explicit cast

// Use generics instead of object — no boxing
List<int> typed = new List<int>(); // ✅
ArrayList legacy = new ArrayList(); // ❌ boxes every int
```

---

## ref, in, and Span\<T\> for Performance

Avoid unnecessary copies of large structs:

```cs
// 'in' — pass by reference, read-only — avoids copying large structs
public static double Distance(in Point a, in Point b)
    => Math.Sqrt(Math.Pow(b.X - a.X, 2) + Math.Pow(b.Y - a.Y, 2));

// Span<T> — zero-allocation slice of stack or heap memory
Span<int> slice = stackalloc int[10]; // stack-allocated, no GC pressure
```

---

## Related Notes

- [[Garbage_Collection|Garbage Collection & IDisposable]]
- [[Optimization_Tips|Optimisation Tips]]
- [[../Language_Reference/CLR_BCL|CLR & BCL — runtime overview]]
