---
tags:
  - csharp/basics
aliases:
  - Conditionals
  - Loops
  - Switch
created: 2025-12-10
modified: 2026-04-30 17:38:09
---

# Control Flow — Conditionals, Loops & Pattern Matching

[[Basics_MOC|← Basics]]

---

## if / else if / else

```cs
if (input == null)
    return String.Empty;
else if (input.Length <= length)
    return input.Trim().PadLeft(length, padChar);
else
    throw new ArgumentException("Input too long");
```

---

## switch Statement (classic)

```cs
switch (padChar)
{
    case ' ':
    case '|':                             // fall-through
        return input.Trim().PadLeft(length, padChar);
    case '0':
        return input.Trim().PadRight(length, padChar);
    default:
        Console.WriteLine("No match");
        break;
}
```

---

## switch Expression (C# 8+)

Returns a value directly.

```cs
static ShiftDays GetShiftDays(DayOfWeek day) => day switch
{
    DayOfWeek.Monday    => ShiftDays.Monday,
    DayOfWeek.Tuesday   => ShiftDays.Tuesday,
    DayOfWeek.Friday    => ShiftDays.Friday,
    _                   => throw new ArgumentException("Invalid day")
};
```

### Property Pattern

```cs
static bool IsWeekendNightShift(DateTime d) => d switch
{
    { Hour: >= 15, DayOfWeek: DayOfWeek.Friday or DayOfWeek.Saturday } => true,
    _ => false
};
```

### Guard (when) Clauses

```cs
var result = person switch
{
    ShiftWorker sw when sw.StartDate.Year > 2020 => $"{sw.FirstName}: {sw.StartDate}",
    ShiftWorker sw                               => "Older employee",
    Manager mgr                                  => $"{mgr.FirstName}: {mgr.NumberOfDirectReports} reports",
    _                                            => string.Empty
};
```

### Positional / Relational Patterns

```cs
public static string ComputeDiscount(Order order) => order switch
{
    { Total: < 100 }  => "Low",
    { Total: > 1000 } => "High",
    _                 => "Standard"
};
```

---

## Loops

```cs
// for
for (int i = 0; i < 10; i++) { ... }

// while (top-checked)
while (condition) { ... }

// do-while (bottom-checked — always runs at least once)
do { ... } while (condition);

// foreach
foreach (var item in collection) { ... }
```

> [!warning] **do-while** always executes the body at least once — remember this when tracing iteration counts.

---

## is and as

```cs
// is — type-test, returns bool
if (obj is IStorable) { ... }

// is — type-test + pattern variable
if (sender is Solution sol)
    Console.WriteLine(sol.RandomNumber);

// as — cast or null (never throws InvalidCastException)
IStorable? stor = obj as IStorable;
if (stor != null) stor.Load();
```

---

## Related Notes

- [[Pattern_Matching|Pattern Matching (advanced)]]
- [[Variables_Types|Variables & Types]]
