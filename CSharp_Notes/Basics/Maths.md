---
tags:
  - csharp/basics
aliases:
  - Math
  - Math Class
  - C# Maths
created: 2025-08-08
modified: 2026-04-30 17:38:09
---

# C# Maths

[[Basics_MOC|← Basics]]

---

## Math Class (System.Math)

All methods are static — no instantiation needed.

```cs
// Absolute value
Math.Abs(-5)         // 5
Math.Abs(-3.7)       // 3.7

// Power & roots
Math.Pow(2, 10)      // 1024.0
Math.Sqrt(144)       // 12.0
Math.Cbrt(27)        // 3.0

// Min / Max / Clamp
Math.Max(3, 7)       // 7
Math.Min(3, 7)       // 3
Math.Clamp(15, 0, 10) // 10  — clamps value to [min, max] range

// Rounding
Math.Round(3.5)      // 4   (banker's rounding by default)
Math.Round(3.456, 2) // 3.46
Math.Floor(3.9)      // 3.0
Math.Ceiling(3.1)    // 4.0
Math.Truncate(3.9)   // 3.0  (toward zero)

// Logarithms
Math.Log(Math.E)     // 1.0  (natural log)
Math.Log10(1000)     // 3.0
Math.Log(8, 2)       // 3.0  (log base 2)

// Constants
Math.PI              // 3.14159...
Math.E               // 2.71828...
Math.Tau             // 6.28318...  (2π)
```

---

## Integer Arithmetic Gotchas

```cs
// Integer division — truncates, does NOT round
int result = 7 / 2;   // 3, not 3.5

// To get a decimal result, cast at least one operand
double r = (double)7 / 2;  // 3.5
double r2 = 7.0 / 2;       // 3.5

// Modulo
int rem = 10 % 3;   // 1
int neg = -10 % 3;  // -1  (sign follows dividend in C#)
```

---

## Numeric Type Precision

```
float   ← least precise (~7 digits)   → literal suffix: f  (e.g. 2.0f)
double  ← default for decimals         → literal suffix: d  (e.g. 2.0d, or just 2.0)
decimal ← most precise (financial)     → literal suffix: m  (e.g. 10.99m)
```

```cs
float   f = 1.23456789f;   // ~7 significant digits
double  d = 1.23456789012; // ~15-17 significant digits
decimal m = 1.23456789012345678m; // 28-29 significant digits
```

> [!warning] Never use `float` or `double` for money. Use `decimal`.

---

## Random

```cs
Random rng = new Random();         // seeded from system clock
Random rng2 = new Random(42);      // fixed seed — reproducible

int    n = rng.Next(0, 100);       // [0, 100)
double d = rng.NextDouble();        // [0.0, 1.0)
float  f = (float)rng.NextDouble() * max;
```

---

## Numeric Formatting

```cs
Console.WriteLine($"{1234:N2}");    // 1,234.00
Console.WriteLine($"{0.456:P1}");   // 45.6%
Console.WriteLine($"{255:X}");      // FF
Console.WriteLine($"{1234:C2}");    // £1,234.00 (locale-dependent)
```

---

## Convert vs Cast vs Parse

```cs
// Cast — truncates, no error message on overflow (unchecked)
int fromFloat = (int)3.9;   // 3

// Convert — rounds, throws OverflowException on overflow
int fromConvert = Convert.ToInt32(3.9);  // 4
int fromString  = Convert.ToInt32("42"); // 42

// Parse — from string only, throws FormatException on bad input
int parsed  = int.Parse("42");
bool ok     = int.TryParse("??", out int result); // false — safe
```

---

## Related Notes

- [[Variables_Types|Variables & Types — numeric types and suffixes]]
- [[../Language_Reference/EPAM_Theory|EPAM Theory — float.Parse and FormatException]]
