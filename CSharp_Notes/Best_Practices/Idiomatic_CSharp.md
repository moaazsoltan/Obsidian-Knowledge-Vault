---
tags:
  - csharp/practices
aliases:
  - Idiomatic C#
  - C# Idioms
created: 2026-04-30
modified: 2026-04-30 17:38:09
---

# Idiomatic C#

[[Best_Practices_MOC|← Best Practices]]

---

## Use var Where the Type Is Obvious

`var` reduces noise without sacrificing readability when the type is clear from context.

```cs
// ✅ Type obvious from the right-hand side
var names   = new List<string>();
var sensor  = new TemperatureSensor();

// ❌ Unclear — what is GetResult() returning?
var result  = GetResult();
```

---

## Expression-Bodied Members

Prefer for simple single-expression methods and properties.

```cs
// ✅ Concise
public string FullName => $"{FirstName} {LastName}";
public int    Square(int x) => x * x;

// Only use statement body when there's actual logic to follow
public void Process()
{
    ValidateInput();
    Save();
    NotifyObservers();
}
```

---

## Null Safety — Prefer ?. and ??

```cs
// Null-conditional — short-circuits if left side is null
string? name = user?.Profile?.Name;

// Null-coalescing — default if null
string display = name ?? "Anonymous";

// Null-coalescing assignment — assign only if currently null
user.Name ??= "Default";
```

---

## Pattern Matching Over Casting

```cs
// ❌ Old style
if (animal is Dog)
{
    var dog = (Dog)animal;
    dog.Bark();
}

// ✅ Pattern matching — safe and concise
if (animal is Dog dog)
    dog.Bark();

// Switch expression (C# 8+)
string label = shape switch
{
    Circle c   => $"Circle r={c.Radius}",
    Rectangle r => $"Rect {r.Width}×{r.Height}",
    _          => "Unknown"
};
```

---

## nameof() Over Magic Strings

```cs
// ❌ Fragile — breaks silently if property is renamed
PropertyChanged?.Invoke(this, new PropertyChangedEventArgs("UserName"));

// ✅ Refactoring-safe
PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(UserName)));
```

---

## Prefer Generic Collections

```cs
// ❌ Non-generic — no type safety, boxes value types
ArrayList list = new ArrayList();
Hashtable map  = new Hashtable();

// ✅ Generic — type-safe, no boxing
List<string>              list = new();
Dictionary<string, int>   map  = new();
```

---

## using Declarations Over Manual Try/Finally

```cs
// ❌ Verbose
FileStream stream = File.OpenRead(path);
try { /* ... */ }
finally { stream.Dispose(); }

// ✅ Clean — Dispose() called automatically at scope end
using var stream = File.OpenRead(path);
```

---

## Related Notes

- [[Style_And_Conventions|Style & Code Conventions]]
- [[../Basics/Naming_Conventions|Naming & Typing Conventions]]
- [[../Basics/Pattern_Matching|Pattern Matching]]
