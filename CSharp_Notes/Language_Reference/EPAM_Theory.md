---
tags:
  - csharp/reference
  - csharp/quiz
aliases:
  - EPAM Theory
  - Quiz
  - Interview Prep
created: 2026-01-29
modified: 2026-04-30 17:38:09
---

# EPAM / Interview Theory — Quiz Coverage

[[Language_Reference_MOC|← Language Reference]]

> Condensed from EPAM quiz screenshots. Use as rapid review before assessments.

---

## LINQ Essentials

### Filtering → `Where` + `ToList`

```cs
var result = persons.Where(p => p.Age > 18).ToList();
```

### Sorting — LINQ vs List.Sort

- `List<T>.Sort(...)` → **mutates** the original list
- `OrderBy(...)` / `OrderByDescending(...)` → returns a **new ordered sequence**

### Single-Item Methods

| Method | Returns | Throws if |
|---|---|---|
| `First()` | First match | No match |
| `FirstOrDefault()` | First match or `default` | — |
| `Single()` | Only match | No match **or** >1 match |
| `SingleOrDefault()` | Only match or `default` | >1 match |

---

## Boolean Logic

### AND / OR / NOT

- `x & y` — true only when both true
- `x | y` — true when at least one true
- `!x` — flips truth value

### De Morgan's Laws

```
!(x & y)  ≡  !x | !y
!(x | y)  ≡  !x & !y
```

### Short-circuit Operators

- `&&` and `||` — short-circuit (don't evaluate right side if result is already known)
- `&` and `|` — evaluate both sides (bitwise for integers)

---

## Parameters: ref / out / in

```cs
// Default — by value (copy), caller unaffected
void Set(int i) { i = 2; }

// ref — by reference, must be initialised before call
void Set(ref int i) { i = 2; }

// out — by reference, method MUST assign, need not be initialised
void Get(out int i) { i = 42; }

// in — by reference, read-only inside method (perf for large structs)
void Read(in BigStruct s) { /* s is immutable here */ }
```

---

## Static Classes & Constructors

- `static class` → cannot be instantiated, only static members
- Static constructor:
  - No access modifier, no parameters
  - Runs **once** automatically before first use
  - `static MyClass() { ... }`
- No instance constructors (`MyClass()` or `MyClass(object obj)`) are allowed in a static class

---

## Arrays — Multi-dimensional vs Jagged

```cs
// Multi-dimensional (rectangular)
long[,,] a = new long[,,] { ... };
a[x, y, z] // access

// Jagged (arrays of arrays)
char[][][] c;
c[i][j][k] // access — each inner array can have different length
```

---

## Indexing & Ranges (C# 8+)

```cs
arr[^1]      // last element
arr[^2]      // second from last
arr[..^1]    // all except last
arr[^3..^0]  // last 3 elements (^0 = end, exclusive)
```

---

## Casting: as vs Direct Cast

| | `as T` | `(T)obj` |
|---|---|---|
| On failure | Returns `null` | Throws `InvalidCastException` |
| Safe? | ✅ | ❌ if incompatible |

---

## Properties — Which Allow External Writes?

| Property | External write `myObj.Value = 1`? |
|---|---|
| `{ get; set; }` | ✅ |
| `{ get; private set; }` | ❌ |
| `{ get; init; }` | ✅ only during `new MyClass { Value = 1 }` |
| `{ get; }` | ❌ |
| `{ private get; set; }` | ✅ write, ❌ read |

---

## String.Join

```cs
// Joins with no separator
string result = string.Join(string.Empty, chars);
```

---

## TextWriter / StreamWriter Hierarchy

```
TextWriter
├── StreamWriter ✅
└── StringWriter ✅

Stream       ❌  (not a TextWriter)
BinaryWriter ❌  (different hierarchy)
```

---

## Static Members — Spotting Them

```cs
static int value;                 // static field
int GetValue { get => value; }    // property (not a method)
static MyClass() { value = 1; }   // static constructor
```

---

## Control Flow — Boundary Tracing

Watch out for:
- `<=` vs `<` boundary conditions
- `else if` — only runs if previous `if` didn't
- `do-while` — executes at least once

---

## Parsing & Exceptions

```cs
// float.Parse throws FormatException on bad input
try {
    float val = float.Parse("not-a-number");
}
catch (FormatException) {
    // handle
}

// Culture-aware separators can catch people out — "3,000" vs "3.000"
```

---

## FileSystemInfo Hierarchy

```
FileSystemInfo
├── FileInfo      ✅
└── DirectoryInfo ✅

DriveInfo  ❌ (separate type)
File       ❌ (static helper)
Directory  ❌ (static helper)
```

---

## Related Notes

- [[CLR_BCL|CLR, BCL & Infrastructure]]
- [[../LINQ_Functional/LINQ|LINQ]]
- [[../Basics/Control_Flow|Control Flow]]
- [[../Error_Handling/Exception_Handling|Exception Handling]]
