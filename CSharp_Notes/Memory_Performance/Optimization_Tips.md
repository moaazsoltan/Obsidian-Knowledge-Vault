---
tags:
  - csharp/memory
aliases:
  - Performance
  - StringBuilder
  - Lazy
  - Optimisation
created: 2026-04-30
modified: 2026-04-30 17:38:09
---

# Optimisation Tips & Patterns

[[Memory_Performance_MOC|← Memory & Performance]]

---

## StringBuilder — String Concatenation

Strings in C# are **immutable**. Each `+` or `+=` in a loop creates a new string on the heap.

```cs
// BAD — O(n²) heap allocations
string result = "";
for (int i = 0; i < 1000; i++)
    result += i.ToString(); // new string object each iteration

// GOOD — single buffer, one ToString at end
var sb = new StringBuilder(4096); // pre-allocate if size is known
for (int i = 0; i < 1000; i++)
    sb.Append(i);
string result = sb.ToString();
```

---

## Lazy\<T\> — Deferred Initialisation

Delays creation of an expensive object until first use.

```cs
private Lazy<ExpensiveService> _service = new Lazy<ExpensiveService>(
    () => new ExpensiveService());

// Only instantiated on first access
ExpensiveService svc = _service.Value;
```

---

## Memory Leak Patterns

| Cause | Description | Fix |
|---|---|---|
| Event subscriptions | Publisher outlives subscriber | Unsubscribe `-=` or use `IDisposable` |
| Static collections | Objects added but never removed | Clear or use weak references |
| Long-lived closures | Lambda captures large object; lambda lives on | Keep closure scope narrow |

---

## Quick Optimisation Checklist

- [ ] Use `StringBuilder` for string-heavy loops
- [ ] Use `List<T>` not `ArrayList` (avoids boxing)
- [ ] Dispose of `IDisposable` objects with `using`
- [ ] Unsubscribe from events when subscribers are done
- [ ] Prefer `struct` for small, short-lived value data
- [ ] Use `Span<T>` / `Memory<T>` for hot-path buffer slicing
- [ ] Cache expensive `Regex` instances (don't compile per call)
- [ ] Pre-allocate `StringBuilder` / `List<T>` capacity when size is known

---

## Related Notes

- [[Garbage_Collection|Garbage Collection & IDisposable]]
- [[References_And_Copies|References, Copies & Stack vs Heap]]
- [[../Language_Reference/CLR_BCL|CLR, BCL — boxing and GC overview]]
