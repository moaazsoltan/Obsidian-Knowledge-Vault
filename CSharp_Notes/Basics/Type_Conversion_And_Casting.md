---
tags:
  - csharp/basics
aliases:
  - Type Conversion
  - Casting
  - TryParse
created: 2026-04-30
modified: 2026-04-30 17:38:09
---

# Type Conversion & Casting

[[Basics_MOC|← Basics]]

---

## Implicit Conversion

Happens automatically when there is no risk of data loss.

```cs
int    i = 42;
long   l = i;    // int → long ✅ implicit (wider type, no loss)
double d = i;    // int → double ✅ implicit
```

---

## Explicit Cast

Required when conversion might lose data. You take responsibility.

```cs
double d = 9.99;
int    i = (int)d; // explicit cast — truncates, i = 9

long   l = 1_000_000_000_000L;
int    n = (int)l; // may overflow — you accept that risk
```

---

## Convert Class

Safer numeric conversions with clearer intent. Throws `OverflowException` on overflow (unlike a plain cast).

```cs
string s  = "42";
int    i  = Convert.ToInt32(s);
double d  = Convert.ToDouble("3.14");
bool   b  = Convert.ToBoolean(1);     // 1 → true
string ns = Convert.ToString(42);
```

---

## Parse

String → numeric type. Throws `FormatException` if the string is invalid.

```cs
int    i = int.Parse("42");
double d = double.Parse("3.14");
```

---

## TryParse — Safe Parsing

Returns `false` instead of throwing — use this when input is untrusted (user input, files, APIs).

```cs
if (int.TryParse(input, out int value))
{
    Console.WriteLine($"Parsed: {value}");
}
else
{
    Console.WriteLine("Not a valid integer");
}

// With DateTime
if (DateTime.TryParse(dateString, out DateTime dt))
    ProcessDate(dt);
```

---

## as and is — Reference Type Conversion

```cs
object obj = "Hello";

// as — returns null if incompatible (no exception)
string? s = obj as string;
if (s != null) Console.WriteLine(s.Length);

// is — type check
if (obj is string str)
    Console.WriteLine(str.Length); // str is already typed
```

> [!tip] Prefer `is` with pattern matching over `as` — it checks and assigns in one step, and handles null correctly.

---

## Conversion Summary

| Method | Use case | On failure |
|---|---|---|
| Implicit | Safe widening (int → long, float → double) | N/A |
| `(Type)` cast | Known-safe narrowing or numeric precision loss | May overflow silently |
| `Convert.ToX()` | Cross-type conversions with string support | `OverflowException` |
| `Type.Parse()` | Trusted string → numeric | `FormatException` |
| `Type.TryParse()` | Untrusted string → numeric | Returns `false` |
| `as` | Reference type downcast | Returns `null` |
| `is` / pattern match | Type check + cast combined | Falls through `if` |

---

## Related Notes

- [[Variables_Types|Variables & Types]]
- [[../OOP/Polymorphism|Polymorphism — casting with is/as]]
- [[../Basics/Pattern_Matching|Pattern Matching]]
