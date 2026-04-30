---
tags:
  - csharp/basics
aliases:
  - Variables
  - Types
created: 2026-01-18
modified: 2026-04-30 17:38:09
---

# Variables & Types

[[Basics_MOC|← Basics]]

---

## Primitive Types

```cs
int    i = 10;
float  f = 2.0f;
decimal d = 10.0m;
bool   b = true;
char   c = 'c';
string str = "a string";

// Implicit (var)
var x = 10;
var z = "Hello!";
```

> [!info] `var` lets the compiler infer the type. The type is still static — it's fixed at compile time.

---

## Arrays

```cs
int[] vals = new int[5];
string[] strs = { "one", "two", "three" };
```

### Multi-dimensional vs Jagged

```cs
// Rectangular (multi-dimensional) — fixed dimensions
long[,,] a = new long[,,] { ... };
// Access: a[x, y, z]

// Jagged — arrays of arrays, each can have different length
char[][][] c;
// Access: c[i][j][k]
```

### Index-from-end & Ranges (C# 8+)

```cs
arr[^1]       // last element
arr[^2]       // second from last
arr[..^1]     // all except last
arr[^3..^0]   // last 3 elements
```

> [!tip] Ranges produce slices. `^0` means "end" and is exclusive.

---

## Implicit Conversion

```cs
int i = 10;
long bignum = i; // implicit: int fits in long
```

## Explicit Conversion (Cast)

```cs
float i_to_f = (float)i;
int f_to_i = (int)f;
```

---

## Nullable Types

> Must be enabled in `.csproj`: `<Nullable>enable</Nullable>`

```cs
string? input = null;
int?    age   = null;
Nullable<int> age2 = null;

age = 17;

// Checking
if (age.HasValue)
    Console.WriteLine($"Age is: {age}");
```

### Null Assignment Operators

```cs
age ??= 12;              // if age is null, assign 12
int definiteInt = age ?? 17; // if age is null, use 17
// Equivalent to:
// definiteInt = age != null ? age.Value : 17
```

### Null-Conditional Operator

```cs
// Short-circuits if null — avoids NullReferenceException
string result = input?.Trim()?.PadLeft(15, '0');
```

---

## Dynamic Variables

Dynamic variables skip compile-time type checking. Errors surface at runtime only.

```cs
public static int GetAnswer(dynamic answerGenerator, int number)
{
    return answerGenerator.GenerateAnswer(number);
}
```

> [!warning] Use sparingly. Removes compile-time safety.

---

## Enums

```cs
public enum ShiftDays {
    Monday = 1,
    Tuesday = 2,
    Wednesday = 4,
    Thursday = 8,
    Friday = 16
}
```

### Flags Enum (multiple values)

```cs
[Flags]
public enum ShiftDays : short {
    Sunday = 1, Monday = 2, Tuesday = 4,
    Wednesday = 8, Thursday = 16, Friday = 32,
    Saturday = 64, Weekend = 65
}

// Combining
d.DaysAvailable = ShiftDays.Monday | ShiftDays.Tuesday;

// Testing
bool availableMonday = d.DaysAvailable.HasFlag(ShiftDays.Monday);
bool availSaturday   = (d.DaysAvailable & ShiftDays.Saturday) == ShiftDays.Saturday;

// Reflection
var names  = System.Enum.GetNames(typeof(ShiftDays));
var values = (short[])System.Enum.GetValues(typeof(ShiftDays));
```

---

## Tuples (C# 7+)

```cs
(int a, int b) tup1 = (5, 10);
var tup2 = ("Some text", 10.5);

// Mutable
tup1.b = 20;

// Returning from a function
static (int, int) PlusTimes(int a, int b) => (a + b, a * b);
(int sum, int product) result = PlusTimes(6, 12);
```

---

## `const` vs `readonly`

| | `const` | `readonly` |
|---|---|---|
| Set at | Compile time | Compile or runtime (in constructor) |
| Implicit `static` | ✅ | ❌ |
| Use on local vars | ✅ | ❌ |

```cs
public const string CONFIG_DB_NAME = "DatabaseName";      // never changes
public static readonly string SERVER = "TargetServer";    // can change at startup
```

---

## Related Notes

- [[Operators|Operators & Null-Coalescing]]
- [[../OOP/Structs_Records|Structs & Records]]
- [[../Language_Reference/CLR_BCL|CLR, BCL & .NET Infrastructure]]
