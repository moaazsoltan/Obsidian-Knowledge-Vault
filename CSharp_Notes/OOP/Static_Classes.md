---
tags:
  - csharp/oop
aliases:
  - Static
  - const
  - readonly
created: 2026-01-16
modified: 2026-04-30 17:38:09
---

# Static Classes, const & readonly

[[OOP_MOC|← OOP]]

---

## Static Classes

A static class **cannot be instantiated**. All members must be static.

```cs
namespace LinkedIn.Essentials
{
    static class Constants
    {
        private static string connectionString;

        public static readonly string CONFIG_SERVER_NAME = "TargetServer"; // set at init
        public const  string CONFIG_DB_NAME = "DatabaseName";              // compile-time only

        public static int MyProperty { get; set; }

        public static DateTime GetDateTimeFromDateOnly(DateOnly input)
            => new DateTime(input.Year, input.Month, input.Day);

        // Static constructor — runs once, before first use
        static Constants()
        {
            connectionString = "Server=..."; // load from config
        }
    }
}

// Usage — no 'new', just the class name
string db = Constants.CONFIG_DB_NAME;
```

---

## const vs readonly

| | `const` | `readonly` |
|---|---|---|
| Value set at | Compile time | Compile time **or** in constructor |
| Implicit `static` | ✅ | ❌ (use `static readonly` explicitly) |
| Works on local vars | ✅ | ❌ |
| Can change at runtime | ❌ | ❌ after constructor |

```cs
public const  string NEVER_CHANGES = "Fixed";         // baked into callers at compile time
public static readonly string STARTUP_VALUE = LoadFromConfig(); // set once at runtime
```

> [!tip] Prefer `static readonly` for values that could theoretically change between builds (connection strings, version numbers). Use `const` only for truly invariant compile-time literals.

---

## Static Constructor

- No access modifier, no parameters.
- Runs **once**, automatically, before the type is first used.
- Used to initialise static fields.

```cs
static MyClass()
{
    connectionString = "Server=...";
}
```

> [!info] From [[../Language_Reference/CLR_BCL#Constructors|EPAM Theory]]: A `static class` can **only** have a static constructor — no instance constructors.

---

## Related Notes

- [[Classes_Objects|Classes & Objects]]
- [[../Language_Reference/CLR_BCL|CLR, BCL & .NET Infrastructure]]
