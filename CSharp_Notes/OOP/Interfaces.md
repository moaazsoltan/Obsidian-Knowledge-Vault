---
tags:
  - csharp/oop
aliases:
  - Interfaces
  - is
  - as
created: 2026-02-02
modified: 2026-04-30 17:38:09
---

# Interfaces

[[OOP_MOC|← OOP]]

---

## Key Rules

- Interfaces define a **contract** — what a type can do, not how.
- A class can implement **any number** of interfaces.
- Interfaces can have **properties** (get/set) but **not instance fields**.
- Since C# 8, interfaces can have **default method implementations** (use sparingly).

```cs
public interface IPerson
{
    string FirstName { get; set; }
    string LastName  { get; set; }
    int    Id        { get; set; }
}

public class Employee : IPerson
{
    public string FirstName { get; set; }
    public string LastName  { get; set; }
    public int    Id        { get; set; }
}
```

---

## is and as

### `is` — type test (returns bool)

```cs
if (obj is IStorable)
    obj.Save();

// Pattern variable form (C# 7+)
if (sender is Solution sol)
    Console.WriteLine(sol.RandomNumber);
```

### `as` — safe cast (returns null on failure, never throws)

```cs
IStorable? stor = obj as IStorable;
if (stor != null)
    stor.Load();
```

> [!important] `as` vs direct cast `(Type)`:
> - `as` → returns `null` if incompatible
> - `(Type)` → throws `InvalidCastException` if incompatible

---

## Explicit Interface Implementation

When a class implements two interfaces with identically named members:

```cs
class C : IA, IB
{
    void IA.SomeMethod() { ... }
    void IB.SomeMethod() { ... }
}

// Caller must cast to the specific interface:
IA i1 = obj as IA;
i1.SomeMethod(); // calls IA's version

IB i2 = obj as IB;
i2.SomeMethod(); // calls IB's version
```

---

## Common .NET Interfaces

| Interface | Purpose |
|---|---|
| `IComparable<T>` | Custom sort order |
| `IEnumerable<T>` | Iteration (`foreach`) |
| `IEnumerator<T>` | Manual cursor iteration |
| `IDisposable` | Deterministic cleanup (`using`) |
| `INotifyPropertyChanged` | Property-change notifications (UI/data binding) |

---

## INotifyPropertyChanged

Used heavily in WPF/MAUI data binding. See [[../Design_Patterns/Observer_Pattern|Observer Pattern]] for the full pattern.

```cs
public class RandomVm : INotifyPropertyChanged
{
    private float _randomNumber;
    public event PropertyChangedEventHandler? PropertyChanged;

    public float RandomNumber
    {
        get => _randomNumber;
        private set
        {
            _randomNumber = value;
            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(RandomNumber)));
        }
    }
}
```

---

## Related Notes

- [[Inheritance|Inheritance & Abstract Classes]]
- [[Generics|Generics]]
- [[../Design_Patterns/Observer_Pattern|Observer Pattern]]
