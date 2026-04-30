---
tags:
  - csharp/oop
aliases:
  - Generics
  - Generic Constraints
created: 2026-01-19
modified: 2026-04-30 17:38:09
---

# Generics

[[OOP_MOC|← OOP]]

---

## Why Generics?

- Using `object` requires **boxing/unboxing** — expensive.
- Generics let the compiler generate type-specific code at compile time.
- You get **type safety** without performance cost.

---

## Generic Method

```cs
static void Swap<T>(ref T A, ref T B)
{
    T temp = A;
    A = B;
    B = temp;
}

// Usage
Swap(ref p1, ref p2); // compiler infers T = Person
```

---

## Generic Interface

```cs
public interface IMapper<S, T>
{
    T Map(S source);
}

public class PersonToCustomerMapper : IMapper<Person, Customer>
{
    public Customer Map(Person p)
        => new Customer(p.FirstName + " " + p.LastName, p.Age);
}

// Usage via extension method on the type
public T Map<T>(IMapper<Person, T> mapper) => mapper.Map(this);
```

---

## Generic Constraints

Constraints tell the compiler what operations are valid on `T`.

```cs
// T must be: a class, implement IComparable<T>, and be constructable (new())
public class Sorter<T> where T : class, IComparable<T>, new()
{
    public void Sort(T[] items)
    {
        for (int i = 0; i < items.Length; i++)
        for (int j = 0; j < items.Length; j++)
            if (items[i].CompareTo(items[j]) < 0)
            {
                T temp = items[i];
                items[i] = items[j];
                items[j] = temp;
            }
    }
}
```

| Constraint | Meaning |
|---|---|
| `where T : class` | Reference type |
| `where T : struct` | Value type |
| `where T : new()` | Has a parameterless constructor |
| `where T : SomeBase` | Inherits from `SomeBase` |
| `where T : ISomeInterface` | Implements `ISomeInterface` |

---

## Nullable Generics

```cs
Nullable<int> x = 7;
Nullable<int> y = null;

Console.WriteLine(y.HasValue ? y.Value.ToString() : "No Value");
Console.WriteLine(y.GetValueOrDefault(0)); // 0 if null
```

---

## Task<T> — Generic Container for Async

```cs
Task<int>        // eventually returns int
Task<(int, int)> // eventually returns a tuple

public static (int min, int max) FindLimits(int[] numbers, Solver solver)
{
    Task<int> minTask = solver.MinAsync(numbers);
    Task<int> maxTask = solver.MaxAsync(numbers);
    Task.WaitAll(minTask, maxTask);
    return (minTask.Result, maxTask.Result);
}
```

---

## Related Notes

- [[Interfaces|Interfaces]]
- [[../Functions_Delegates/Delegates_Actions_Funcs|Delegates, Actions & Funcs]]
- [[../Concurrency/Async_Await|Async & Await]]
