---
tags:
  - csharp/delegates
aliases:
  - Delegates
  - Action
  - Func
  - Multicast
created: 2026-01-24
modified: 2026-04-30 17:38:09
---

# Delegates, Actions & Funcs

[[Functions_Delegates_MOC|← Functions & Delegates]]

---

## What is a Delegate?

> Think of it as a **typed function placeholder** — a variable that holds a method.

```cs
// Custom delegate declaration
delegate string MyDelegate(int arg1, int arg2);

// Explicit assignment
string Func1(int a, int b) => (a + b).ToString();
MyDelegate d = Func1;

// Anonymous delegate
MyDelegate f = delegate(int a, int b)
{
    return (a + b).ToString();
};
```

---

## Generic Built-in Delegates

Rather than defining custom delegates, prefer the built-in generic ones:

| Type | Return | Purpose |
|---|---|---|
| `Action<T>` | `void` | Perform a side-effect |
| `Func<T, TResult>` | `TResult` | Compute and return a value |
| `Predicate<T>` | `bool` | Test a condition |

```cs
// Action — does something, returns nothing
Action<string> print = s => Console.WriteLine(s);
print("Hello");

// Func — last type param is always the return type
Func<string, int> getLength = s => s.Length;
int len = getLength("Hello"); // 5

// Func with multiple params
Func<int, int, int> add = (a, b) => a + b;
```

---

## Multicast Delegates

Delegates can be **chained** — multiple methods called in sequence.

```cs
Action greet = HelloSimple;
greet += HelloCaps; // subscribe

greet();            // runs both HelloSimple then HelloCaps

greet -= HelloCaps; // unsubscribe
greet();            // runs only HelloSimple
```

```cs
// Iterating a list of delegates
IList<Delegate> dels = new List<Delegate>();
dels.Add(HelloSimple);
dels.Add(HelloCaps);
foreach (var d in dels) d.DynamicInvoke();
```

---

## Passing Delegates as Parameters

```cs
// Passing an Action
static void PassMeWork(Action<string> work)
{
    work("Delegates!");
}
PassMeWork(s => Console.WriteLine(s));

// Passing a Func
static void PassMeLogic(Func<string, int> worker)
{
    int count = worker("Hello");
    Console.WriteLine($"Result: {count}");
}
PassMeLogic(s => s.Length);
```

---

## Events vs Delegates

- **Delegate** — a plain function reference. Anyone holding it can invoke it.
- **Event** — a delegate with **subscription rules**: outsiders can only `+=` or `-=`. Only the declaring class can invoke it.

→ See [[Events|Events]] for the `event` keyword in detail.
→ See [[../Design_Patterns/Observer_Pattern|Observer Pattern]] for the full event-driven pattern.

---

## Related Notes

- [[Lambdas|Lambdas & Anonymous Types]]
- [[Events|Events]]
- [[../Design_Patterns/Observer_Pattern|Observer Pattern — Events in depth]]
- [[../OOP/Generics|Generics]]
