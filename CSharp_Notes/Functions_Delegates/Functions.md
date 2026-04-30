---
tags:
  - csharp/basics
aliases:
  - Methods
  - Parameters
created: 2025-12-10
modified: 2026-04-30 17:38:09
---

# Functions & Parameters

[[Functions_Delegates_MOC|← Functions & Delegates]]

---

## Declaration

```cs
// Standard
static int Add(int a, int b) => a + b;

// void
static void PrintLine(string s) => Console.WriteLine(s);

// Expression-bodied (single expression)
public string GetDescription() => $"{Name} by {Author}";
```

---

## Default & Named Parameters

```cs
void PrintWithPrefix(string text, string prefix = "")
{
    Console.WriteLine($"{prefix} {text}");
}

PrintWithPrefix("Hello!");                     // default prefix
PrintWithPrefix("Hello!", ">: ");             // positional
PrintWithPrefix(prefix: "% ", text: "Hello"); // named args
```

---

## ref / out / in

| Keyword | Direction | Init required? | Notes |
|---|---|---|---|
| (none) | by value (copy) | — | Changes don't affect caller |
| `ref` | by reference | ✅ before call | Changes persist |
| `out` | by reference | ❌ | Method must assign before return |
| `in` | by reference (read-only) | ✅ | Performance — avoids copying large structs |

```cs
static void TestRef(ref int arg) { arg += 10; }
static void PlusTimes(int a, int b, out int sum, out int product)
{
    sum     = a + b;
    product = a * b;
}

// Calling
int val = 10;
TestRef(ref val);              // val is now 20

int s, p;
PlusTimes(3, 4, out s, out p); // s=7, p=12
```

---

## Tuples (multiple return values)

```cs
static (int sum, int product) PlusTimes(int a, int b)
    => (a + b, a * b);

var result = PlusTimes(6, 12);
Console.WriteLine($"Sum: {result.sum}, Product: {result.product}");
```

→ For Tuples as a data structure (deconstruction, value semantics), see [[../Data_Structures/Tuples|Tuples]].

---

## Local Functions

Functions defined inside another function — scoped to it.

```cs
static string PadAndTrim(string input, int length, char padChar)
{
    if (input == null)
        return PadEmpty();

    return input.Trim().PadLeft(length, padChar);

    string PadEmpty() => String.Empty.PadLeft(length, padChar); // local
}
```

---

## Params Array

```cs
static int Sum(params int[] numbers)
{
    return numbers.Sum();
}
Sum(1, 2, 3, 4); // pass any number of ints
```

---

## Related Notes

- [[../Basics/Variables_Types|Variables & Types]]
- [[Lambdas|Lambdas & Anonymous Functions]]
- [[Delegates_Actions_Funcs|Delegates, Actions & Funcs]]
