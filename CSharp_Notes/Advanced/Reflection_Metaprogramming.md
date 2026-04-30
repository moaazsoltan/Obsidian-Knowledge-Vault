---
tags:
  - csharp/advanced
aliases:
  - Reflection
  - Metaprogramming
created: 2025-12-15
modified: 2026-04-30 17:38:09
---

# Reflection & Metaprogramming

[[Advanced_MOC|← Advanced]]

> **Reflection** lets your code inspect and invoke types, methods, and properties **at runtime** without knowing them at compile time. It's the foundation of serialisers, ORMs, DI containers, and testing frameworks.

---

## Getting Type Information

```cs
// Three ways to get a Type object
Type t1 = typeof(Employee);           // compile-time (preferred)
Type t2 = employee.GetType();          // runtime, from instance
Type t3 = Type.GetType("MyNs.Employee"); // by full name string
```

---

## Inspecting a Type

```cs
Type t = typeof(Employee);

Console.WriteLine(t.Name);           // "Employee"
Console.WriteLine(t.FullName);       // "MyNs.Employee"
Console.WriteLine(t.IsClass);        // true
Console.WriteLine(t.IsInterface);    // false
Console.WriteLine(t.BaseType?.Name); // "Object" (or base class name)

// Members
MethodInfo[]   methods    = t.GetMethods();
PropertyInfo[] properties = t.GetProperties();
FieldInfo[]    fields     = t.GetFields(BindingFlags.NonPublic | BindingFlags.Instance);
```

---

## Invoking Methods Dynamically

```cs
object instance = Activator.CreateInstance(typeof(Employee));

MethodInfo method = typeof(Employee).GetMethod("ProcessPayroll");
object? result = method?.Invoke(instance, parameters: null);
```

---

## Reading & Writing Properties

```cs
Employee emp = new Employee { FirstName = "Ada" };
PropertyInfo prop = typeof(Employee).GetProperty("FirstName");

// Read
string? value = (string?)prop?.GetValue(emp); // "Ada"

// Write
prop?.SetValue(emp, "Grace");
```

---

## Reading Custom Attributes

```cs
var attr = typeof(OrderService).GetCustomAttribute<AuthorAttribute>();
Console.WriteLine(attr?.Name);

// All attributes on a method
var allAttrs = typeof(MyClass)
    .GetMethod("MyMethod")
    ?.GetCustomAttributes(inherit: true);
```

---

## Activator.CreateInstance

Creates an instance from a type object without knowing the type at compile time:

```cs
// Generic form (compile-time type known)
var emp = Activator.CreateInstance<Employee>();

// Non-generic (runtime type only)
object obj = Activator.CreateInstance(Type.GetType("MyNs.Employee")!);
```

---

## When to Use Reflection

| Use case | Appropriate? |
|---|---|
| Serialisation / deserialisation | ✅ (but prefer source generators in .NET 6+) |
| DI containers wiring types | ✅ |
| Unit test frameworks | ✅ |
| Plugin / extension loading | ✅ |
| Normal application logic | ❌ — prefer direct calls |

> [!warning] Reflection is **slow** compared to direct calls and **bypasses compile-time safety**. Only use it when the type genuinely isn't known at compile time.

---

## Source Generators (Modern Alternative)

.NET 5+ source generators can achieve many reflection use cases **at compile time**, eliminating runtime overhead. The `System.Text.Json` serialiser uses them by default via `[JsonSerializable]`.

```cs
[JsonSerializable(typeof(Employee))]
internal partial class EmployeeContext : JsonSerializerContext { }
```

---

## Related Notes

- [[Attributes_Annotations|Attributes & Annotations]]
- [[../Language_Reference/CLR_BCL|CLR, BCL & Infrastructure — managed code]]
