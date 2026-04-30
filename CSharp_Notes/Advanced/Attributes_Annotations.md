---
tags:
  - csharp/advanced
aliases:
  - Attributes
  - Annotations
  - Decorators
created: 2025-12-15
modified: 2026-04-30 17:38:09
---

# Attributes & Annotations

[[Advanced_MOC|← Advanced]]

> C# uses **attributes** where other languages use "decorators" or "annotations". They are metadata you attach to types, methods, properties, or parameters — readable at runtime via reflection.

---

## Syntax

```cs
[Serializable]
public class MyData { }

[Obsolete("Use NewMethod instead.")]
public void OldMethod() { }

[Required]
[MaxLength(100)]
public string Name { get; set; }
```

Multiple attributes can be stacked or combined:

```cs
[Serializable]
[JsonIgnore]
public string Password { get; set; }

// or on one line
[Serializable, JsonIgnore]
public string Password { get; set; }
```

---

## Common Built-in Attributes

| Attribute | Applied to | Purpose |
|---|---|---|
| `[Serializable]` | Class | Allows .NET serialisation |
| `[Obsolete("msg")]` | Any | Compiler warning when used |
| `[Flags]` | Enum | Enables bitwise combination |
| `[DllImport]` | Method | P/Invoke to native DLL |
| `[Conditional("DEBUG")]` | Method | Method only compiled in named build |
| `[CallerMemberName]` | Parameter | Injects calling method's name |
| `[NotNull]` / `[AllowNull]` | Parameter/Return | Nullable analysis hints |

---

## Attributes in Exception Classes

The `[Serializable]` attribute is required on custom exceptions to support .NET's serialisation pipeline (cross-AppDomain marshalling):

```cs
[Serializable]
public class InvalidOptionException : Exception
{
    public InvalidOptionException() : base() { }
    public InvalidOptionException(string message) : base(message) { }
    public InvalidOptionException(string message, Exception inner) : base(message, inner) { }
    protected InvalidOptionException(SerializationInfo info, StreamingContext ctx) : base(info, ctx) { }
}
```

---

## [Flags] Enum Attribute

```cs
[Flags]
public enum Permissions
{
    None   = 0,
    Read   = 1,
    Write  = 2,
    Delete = 4,
    Admin  = 8
}

// Combine with |
var access = Permissions.Read | Permissions.Write;

// Test with HasFlag or &
bool canWrite = access.HasFlag(Permissions.Write); // true
```

---

## Creating Custom Attributes

```cs
[AttributeUsage(AttributeTargets.Class | AttributeTargets.Method, AllowMultiple = false)]
public class AuthorAttribute : Attribute
{
    public string Name { get; }
    public string Version { get; set; } = "1.0";

    public AuthorAttribute(string name) => Name = name;
}

// Usage
[Author("Ada Lovelace", Version = "2.1")]
public class OrderService { }
```

---

## Reading Attributes via Reflection

```cs
var attr = typeof(OrderService)
    .GetCustomAttribute<AuthorAttribute>();

if (attr != null)
    Console.WriteLine($"Author: {attr.Name}, v{attr.Version}");
```

---

## [CallerMemberName] — Auto-inject Caller Info

Useful in `INotifyPropertyChanged` to avoid string literals:

```cs
private void OnPropertyChanged([CallerMemberName] string propertyName = "")
    => PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));

// Call it without passing the name — compiler fills it in
public string Name
{
    get => _name;
    set { _name = value; OnPropertyChanged(); } // auto → "Name"
}
```

---

## Related Notes

- [[Reflection_Metaprogramming|Reflection & Metaprogramming]]
- [[../Error_Handling/Custom_Exceptions|Custom Exceptions — Serializable]]
- [[../Basics/Variables_Types|Variables & Types — Enums & Flags]]
