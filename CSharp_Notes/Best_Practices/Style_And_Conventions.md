---
tags:
  - csharp/practices
aliases:
  - Code Style
  - C# Conventions
created: 2026-04-30
modified: 2026-04-30 17:38:09
---

# Style & Code Conventions

[[Best_Practices_MOC|← Best Practices]]

---

## File & Project Organisation

```
MyProject/
├── Models/          ← data types (classes, records, structs)
├── Services/        ← business logic
├── Interfaces/      ← I-prefixed interfaces
├── Extensions/      ← static extension method classes
└── Program.cs       ← entry point
```

One class per file. File name matches the class name.

---

## using Directive Order

```cs
// 1. System namespaces first
using System;
using System.Collections.Generic;
using System.Linq;

// 2. Third-party
using Newtonsoft.Json;

// 3. Internal / project namespaces
using MyProject.Models;
```

Modern C# projects use **global usings** in a `GlobalUsings.cs` file for `System.*` imports — check `.csproj` for `<ImplicitUsings>enable</ImplicitUsings>`.

---

## Bracing Style

C# convention: **Allman style** — opening brace on its own line.

```cs
// ✅ C# convention
public class Employee
{
    public void DoWork()
    {
        if (condition)
        {
            // ...
        }
    }
}
```

Exception: expression-bodied single-liners don't need braces.

---

## XML Documentation Comments

Used by IDEs and tooling to generate hover docs and XML output.

```cs
/// <summary>
/// Calculates the total price including tax.
/// </summary>
/// <param name="subtotal">The pre-tax amount.</param>
/// <returns>Total with tax applied.</returns>
public decimal CalculateTotal(decimal subtotal) { ... }
```

Enable generation in `.csproj`:

```xml
<GenerateDocumentationFile>true</GenerateDocumentationFile>
```

---

## Access Modifier Order (by convention)

Within a class, order members as:

1. Fields (private)
2. Constructors
3. Properties (public)
4. Public methods
5. Private methods

---

## Prefer Immutability Where Possible

```cs
// ✅ init-only property — set once at construction
public string Name { get; init; }

// ✅ readonly field — assigned in constructor, never again
private readonly string _connectionString;

// ✅ record — value equality, immutable by default
public record Point(int X, int Y);
```

---

## Related Notes

- [[Idiomatic_CSharp|Idiomatic C#]]
- [[../Basics/Naming_Conventions|Naming & Typing Conventions]]
- [[../Tools_Ecosystem/Tools_CLI|Tools, CLI & Project Commands]]
