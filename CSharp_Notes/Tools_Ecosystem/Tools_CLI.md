---
tags:
  - csharp/tools
aliases:
  - CLI
  - dotnet CLI
  - Project Setup
created: 2025-12-06
modified: 2026-04-30 17:38:09
---

# Tools, CLI & Project Commands

[[Tools_MOC|← Tools & Ecosystem]]

---

## dotnet CLI — Essential Commands

```bash
# Create a new console project
dotnet new console -n MyProject

# Change into the project directory
cd MyProject

# Build + run
dotnet run

# Build only (produces DLL/EXE in bin/)
dotnet build

# Run the compiled output directly
dotnet bin/Debug/net8.0/MyProject.dll

# Add a NuGet package
dotnet add package Newtonsoft.Json

# Restore packages
dotnet restore

# Run tests
dotnet test
```

---

## Adding a New Class / File

```bash
# Add a class named Edge in the Models folder
dotnet new class -n Edge -o Models
```

---

## Project File (.csproj) Reference

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net8.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
    <GenerateDocumentationFile>true</GenerateDocumentationFile>
    <DocumentationFile>MyProject.xml</DocumentationFile>
  </PropertyGroup>
</Project>
```

| Property | Effect |
|---|---|
| `OutputType` | `Exe` = executable, `Library` = DLL |
| `TargetFramework` | e.g. `net8.0`, `net6.0` |
| `ImplicitUsings` | Auto-includes common `System.*` namespaces |
| `Nullable` | `enable` = nullable reference types on |
| `GenerateDocumentationFile` | Generates XML doc from `///` comments |

---

## .NET Frameworks & Platforms

| Framework | Use Case |
|---|---|
| **ASP.NET Core** | Web applications & APIs |
| **Entity Framework** | Database / ORM |
| **Blazor** | Client-side web apps (C# in browser) |
| **MAUI** | Cross-platform desktop + mobile |
| **Xamarin** | Cross-platform mobile (older) |
| **WPF** | Windows desktop UI |

![[Obsidian_Management/attachments/Pasted image 20260118170928.png]]

---

## NuGet — Package Manager

```bash
dotnet add package Newtonsoft.Json
dotnet add package Microsoft.Extensions.DependencyInjection
dotnet list package
dotnet remove package Newtonsoft.Json
```

> Equivalent to `pip` (Python) / `cargo` (Rust) / `npm` (Node).

---

## Compilation Targets (csc)

```bash
# Compile as library DLL
csc Program.cs /out:mylib.dll /target:library

# Compile as executable
csc Program.cs /out:myapp.exe /target:Exe
```

---

## XML Documentation Comments

```cs
/// <summary>
/// Calculates the total price including tax.
/// </summary>
/// <param name="subtotal">The pre-tax amount.</param>
/// <returns>Total with tax applied.</returns>
public decimal CalculateTotal(decimal subtotal) { ... }
```

Enable in `.csproj`:
```xml
<GenerateDocumentationFile>true</GenerateDocumentationFile>
```

---

## Related Notes

- [[../Language_Reference/CLR_BCL|CLR, BCL & .NET Infrastructure]]
