---
tags:
  - csharp/linq
aliases:
  - LINQ
  - Language Integrated Query
created: 2026-01-24
modified: 2026-04-30 17:38:09
---

# LINQ

[[LINQ_MOC|← LINQ & Functional]]

---

## Two Syntaxes — Same Result

```cs
// Method syntax (fluent, more powerful)
var result = employees
    .Where(e => e.Id > 2)
    .Select(e => e.FirstName);

// Query syntax (SQL-like)
var result = from emp in employees
             where emp.Id > 2
             select emp.FirstName;
```

---

## Core Operators

### Filter — `Where`

```cs
var largeNumbers = numbers.Where(n => n > 10);

var filtered = employees.Where(e => e.Id > 2 && e.FirstName == "Amanda");
```

### Project — `Select`

```cs
// Project to a single field
var names = employees.Select(e => e.FirstName);

// Project to an anonymous type
var summary = employees.Select(e => new { e.FirstName, e.LastName });
```

### Sort — `OrderBy` / `OrderByDescending`

```cs
var sorted = employees.OrderBy(e => e.LastName);
var desc   = employees.OrderByDescending(e => e.Id);

// LINQ sort returns new sequence — doesn't mutate original
// List.Sort() mutates in place
```

### Paging — `Skip` / `Take`

```cs
var page2 = (from emp in employees
             orderby emp.Id ascending
             select emp).Skip(1).Take(3);
```

### Materialise — `ToList` / `ToArray`

```cs
// LINQ queries are lazy — they don't execute until iterated
// Force immediate execution by materialising
List<Employee> list = employees.Where(e => e.IsActive).ToList();
```

---

## Single-Item Methods

| Method | Returns | Throws if... |
|---|---|---|
| `First(pred)` | First match | No match |
| `FirstOrDefault(pred)` | First match or default | — |
| `Single(pred)` | Only match | No match OR >1 match |
| `SingleOrDefault(pred)` | Only match or default | >1 match |
| `Last(pred)` | Last match | No match |

```cs
var amanda = employees.FirstOrDefault(e => e.FirstName == "Amanda");
// Returns null if not found — safe

var only = employees.Single(e => e.Id == 5);
// Throws if 0 or 2+ match — use when exactly 1 is guaranteed
```

---

## Aggregate / Reduce

```cs
int total  = numbers.Sum();
double avg = numbers.Average();
int max    = numbers.Max();
int min    = numbers.Min();
int count  = numbers.Count(n => n > 10);
bool any   = numbers.Any(n => n > 100);
bool all   = numbers.All(n => n > 0);
```

---

## Query Syntax with ToList

```cs
public static List<Order> QueryOrders(Order[] orders)
{
    return (from order in orders
            where order.OrderTotal > 1000
            orderby order.OrderDate ascending
            select order).ToList();
}
```

---

## Deferred Execution

```cs
// This does NOT execute yet
var query = numbers.Where(n => n > 10);

// Executes here (when iterated)
foreach (var n in query) { ... }

// Or force execution
var list = query.ToList(); // executes now, stores result
```

> [!important] If the source collection changes between defining and iterating a query, the query reflects the change. Materialise with `.ToList()` to snapshot.

---

## Related Notes

- [[Lambdas|Lambdas]]
- [[Delegates_Actions_Funcs|Delegates, Actions & Funcs]]
- [[../Data_Structures/Collections|Collections]]
- [[../Language_Reference/Language_Reference_MOC|EPAM Theory — LINQ Quiz Coverage]]
