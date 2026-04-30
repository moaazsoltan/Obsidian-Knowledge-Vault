---
tags:
  - csharp/basics
aliases:
  - Operators
  - Null Coalescing
  - Bitwise
created: 2025-12-10
modified: 2026-04-30 17:38:09
---

# Operators

[[Basics_MOC|← Basics]]

---

## Arithmetic

```cs
int x = 10, y = 3;

x + y   // 13
x - y   // 7
x * y   // 30
x / y   // 3  (integer division — truncates)
x % y   // 1  (modulo — remainder)
```

### Increment / Decrement

```cs
x++;    // post-increment: use x, then add 1
++x;    // pre-increment:  add 1, then use x
x--;
--x;
```

### Compound Assignment

```cs
x += 5;   // x = x + 5
x -= 2;
x *= 3;
x /= 4;
x %= 2;
```

---

## Comparison

```cs
x == y    // equal
x != y    // not equal
x >  y    // greater than
x <  y    // less than
x >= y    // greater than or equal
x <= y    // less than or equal
```

---

## Logical

```cs
// Short-circuit — right side not evaluated if result is already known
bool a = true, b = false;
a && b   // AND — false (b not evaluated if a is false)
a || b   // OR  — true  (b not evaluated if a is true)
!a       // NOT — false

// Non-short-circuit (evaluates both sides; also bitwise on ints)
a & b
a | b
```

> [!tip] Prefer `&&` and `||` in conditions. Use `&` and `|` only when you need both sides evaluated (e.g., when the right side has a necessary side effect).

---

## Null-Coalescing

```cs
string? name = null;

// ?? — use left if not null, otherwise right
string display = name ?? "Unknown";

// ??= — assign right only if left is null
name ??= "Default";
```

---

## Null-Conditional

```cs
// ?. — short-circuits the chain if null, returns null rather than throwing
string? result = input?.Trim()?.PadLeft(10, '0');

// ?[] — safe index access
char? first = str?[0];
```

---

## Ternary

```cs
string label = score >= 50 ? "Pass" : "Fail";

// Nested (keep shallow — gets hard to read quickly)
string grade = score >= 90 ? "A"
             : score >= 75 ? "B"
             : score >= 60 ? "C"
             : "F";
```

---

## Type Operators

```cs
// is — type test, returns bool
if (obj is string s) Console.WriteLine(s.Length); // pattern variable

// as — safe cast, returns null on failure (never throws)
var emp = obj as Employee;

// typeof — gets the Type object at compile time
Type t = typeof(int);

// nameof — gets the string name of a symbol at compile time
Console.WriteLine(nameof(MyProperty)); // "MyProperty"

// sizeof — size in bytes (unsafe context or primitive types)
int size = sizeof(int); // 4
```

---

## Bitwise

```cs
int a = 0b_0101;  // 5
int b = 0b_0011;  // 3

a & b    // 0b_0001 = 1   (AND)
a | b    // 0b_0111 = 7   (OR)
a ^ b    // 0b_0110 = 6   (XOR)
~a       // bitwise NOT
a << 1   // 0b_1010 = 10  (left shift)
a >> 1   // 0b_0010 = 2   (right shift)
```

> [!tip] Bitwise AND `&` is the standard way to test `[Flags]` enums:
> ```cs
> bool hasMonday = (days & ShiftDays.Monday) == ShiftDays.Monday;
> // or cleaner:
> bool hasMonday = days.HasFlag(ShiftDays.Monday);
> ```

---

## Related Notes

- [[Variables_Types|Variables & Types — Nullable types]]
- [[Control_Flow|Control Flow — switch expressions]]
