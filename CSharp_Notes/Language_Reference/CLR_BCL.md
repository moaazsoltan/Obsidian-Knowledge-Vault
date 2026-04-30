---
tags:
  - csharp/reference
aliases:
  - CLR
  - BCL
  - .NET Infrastructure
  - Managed Code
  - Boxing
created: 2026-01-16
modified: 2026-04-30 17:38:09
---

# CLR, BCL & .NET Infrastructure

[[Language_Reference_MOC|← Language Reference]]

---

## The Stack

```
Your C# Code
    ↓ compiled to
MSIL (Microsoft Intermediate Language / Common Intermediate Language)
    ↓ JIT compiled at runtime by
CLR (Common Language Runtime)  ←  "the .NET runtime"
    ↓ produces
Native machine code
```

> Conceptually similar to how the JVM works for Java.

---

## CLR Responsibilities

- **JIT compilation** — converts MSIL to machine code at runtime
- **Garbage collection** — automatic memory management
- **Type safety** — enforces type rules at runtime
- **Security boundaries**
- **Managed ↔ unmanaged interop** — via P/Invoke and COM interop

---

## BCL vs CLR

| | BCL (Base Class Library) | CLR (Runtime) |
|---|---|---|
| What | APIs + implementations | Execution engine |
| Examples | Collections, IO, LINQ, threading (`System.*`) | GC, JIT, type loading |
| Analogy | The tools on a workbench | The factory running the workbench |

> BCL is **not** the runtime — things like GC and JIT are CLR responsibilities, not BCL.

---

## Managed vs Unmanaged Code

| | Managed | Unmanaged |
|---|---|---|
| Memory | CLR handles (GC) | Developer handles |
| Examples | C# code | C, C++ programs |
| Portability | Cross-platform (via JIT) | Architecture-specific |
| Overhead | Small JIT overhead | None |

### Why Unmanaged?
- Low-level CPU architecture access
- Fine-grained memory control
- Bypassing CLR restrictions

> [!warning] Unmanaged constructs in C# (unsafe, pointers) are not recommended. If you need that level of control, you probably should be using C++ directly.

---

## NuGet

The .NET package manager — equivalent to `pip` (Python) / `cargo` (Rust).

```bash
dotnet add package Newtonsoft.Json
dotnet restore
```

---

## Namespaces & Assemblies

- **Namespace** — defines where code is placed, prevents name collisions
- **Assembly** — compiled output (`.dll` or `.exe`); the unit of deployment and referencing

```cs
namespace LinkedIn.Essentials
{
    public class Employee { ... }
}
```

---

## Project Structure (.csproj)

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net8.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
    <GenerateDocumentationFile>true</GenerateDocumentationFile>
  </PropertyGroup>
</Project>
```

### Solution Directory Layout

```
HPlusSports.Core        — business logic / domain layer
HPlusSports.Core.Test   — unit tests for Core
HPlusSports.DAL         — Data Access Layer
HPlusSports.DAL.Test    — tests for DAL
HPlusSports.Models      — shared DTOs / entities
HPlusSports.Web         — web app / startup host
```

---

## Boxing & Unboxing

Converting between value types and reference types (object).

```cs
// Boxing — value type → object (implicit, done by CLR)
int x = 42;
object boxed = x; // heap allocation happens here

// Unboxing — object → value type (explicit, done by programmer)
int y = (int)boxed;
```

> [!warning] Boxing and unboxing are **computationally expensive** — each box allocates a new heap object. This is why `object`-based collections (ArrayList, Hashtable) were replaced by generics.

---

## const & readonly (Language Reference)

| | `const` | `readonly` |
|---|---|---|
| When set | Compile time | Compile time **or** runtime constructor |
| Implicit static | ✅ | ❌ |
| Local vars | ✅ | ❌ |

![[Obsidian_Management/attachments/Pasted image 20260220042810.png]]

---

## Compilation Targets

```bash
# Compile as DLL (library)
csc Program.cs /out:programlibrary.dll /target:library

# Compile as executable
csc person.cs program.cs /out:hello.exe /target:Exe
```

---

## Related Notes

- [[EPAM_Theory|EPAM / Interview Theory]]
- [[../Tools_Ecosystem/Tools_CLI|Tools, CLI & Project Commands]]
- [[../OOP/Static_Classes|Static Classes — const & readonly]]
