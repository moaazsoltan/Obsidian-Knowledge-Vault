---
tags:
  - csharp/delegates
aliases:
  - Extension Methods
created: 2026-01-24
modified: 2026-04-30 17:38:09
---

# Extension Methods

[[Functions_Delegates_MOC|← Functions & Delegates]]

---

## What They Are

Extension methods let you **add methods to existing types** without modifying or subclassing them — including BCL types like `string`, `int`, `IEnumerable<T>`.

---

## Syntax Rules

1. Defined in a **static class**
2. Method is **static**
3. First parameter is the type being extended, prefixed with `this`

```cs
namespace LE_Stack_1.Types;

public static class StringExtensions
{
    // 'this string str' — extends the string type
    public static char Right(this string str)
    {
        return str[str.Length - 1];
    }

    public static bool IsUpperCase(this string s) => s.All(char.IsUpper);
}
```

> [!important] **Include the namespace** — extension methods only appear if their namespace is imported.

```cs
using LE_Stack_1.Types; // required!

string s = "Tomatooo2";
Console.WriteLine(s.Right()); // '2' — called as if it were a string method
```

---

## Extension Methods on Generic Types

```cs
public static class EnumerableExtensions
{
    // Extend IEnumerable<T>
    public static T SecondOrDefault<T>(this IEnumerable<T> source)
        => source.Skip(1).FirstOrDefault();
}

var second = myList.SecondOrDefault();
```

---

## Extension Method on a Custom Type

```cs
public static class PersonExtensions
{
    public static string FullName(this Person p)
        => $"{p.FirstName} {p.LastName}";
}

// Usage
Console.WriteLine(person.FullName());
```

---

## How LINQ Uses Them

All LINQ operators (`Where`, `Select`, `OrderBy`, etc.) are extension methods on `IEnumerable<T>` defined in `System.Linq`. That's why they appear on any collection once you add `using System.Linq;`.

---

## Related Notes

- [[../LINQ_Functional/LINQ|LINQ]]
- [[Delegates_Actions_Funcs|Delegates & Funcs]]
