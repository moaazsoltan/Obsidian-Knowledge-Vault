---
tags:
  - csharp/oop
aliases:
  - Abstract Classes
  - Polymorphism
  - Inheritance
created: 2025-12-10
modified: 2026-04-30 17:38:09
---

# Inheritance & Abstract Classes

[[OOP_MOC|← OOP]]

---

## Core Rule

> C# supports **single base class** inheritance but any number of **interface** implementations.

```cs
public class Manager : Employee, IPerson { ... }
//                     ^^^^^^^^  ^^^^^^^
//                     1 class   any # of interfaces
```

---

## Override vs new vs virtual vs abstract

| Keyword | Meaning |
|---|---|
| `virtual` | Can be overridden (has a default implementation) |
| `abstract` | Must be overridden (no implementation in base) |
| `override` | Replaces a `virtual` or `abstract` member |
| `new` | Hides base member (does **not** participate in polymorphism) |

```cs
public abstract class Employee : IPerson
{
    public string FirstName { get; set; }
    public DateOnly StartDate { get; set; }

    // derived CAN override (has default)
    public virtual DateTime EndDate { get; set; }

    // derived MUST override (no default)
    public abstract int EmployeeId { get; }
    public abstract bool ProcessPayroll();

    // derived can call or hide
    public bool IsActive()
    {
        DateOnly current = DateOnly.FromDateTime(DateTime.Now);
        return current > StartDate && DateTime.Now < EndDate;
    }

    // derived can override or call base
    public virtual void Terminate(DateTime effectiveDate)
    {
        Console.WriteLine("Employee terminated");
        EndDate = effectiveDate;
    }
}

public class ShiftWorker : Employee
{
    public override int EmployeeId { get => 1; }

    public override bool ProcessPayroll()
    {
        Console.WriteLine("Shiftworker payroll");
        return true;
    }

    // 'new' hides (not overrides) — doesn't work via Employee reference
    public new bool IsActive()
    {
        Console.WriteLine("ShiftWorker active");
        return false;
    }
}

public class Manager : Employee
{
    public int NumberOfDirectReports { get; set; }
    public override int EmployeeId   { get => new Random().Next(1, 100); }

    public override bool ProcessPayroll() { ... }

    // Hides Terminate, optionally calls base
    public new void Terminate(DateTime effectiveDate)
    {
        Console.WriteLine("Manager terminated");
        base.Terminate(effectiveDate); // optional — calls the original
    }
}
```

---

## Using Polymorphism

```cs
// Declared as Employee, runtime is Manager
Employee mgr = new Manager { FirstName = "Ada", NumberOfDirectReports = 7 };

mgr.ProcessPayroll(); // → calls Manager's override (polymorphism)
mgr.Terminate(DateTime.Now);
mgr.IsActive();       // → calls Employee's IsActive (Manager used 'new', not 'override')
```

> [!important] `new` breaks the polymorphism chain. `override` preserves it.

---

## Calling Base

```cs
// Call base constructor
public Manager(string fn, string ln) : base(fn, ln) { }

// Call base method inside override
public override void Terminate(DateTime dt)
{
    // manager-specific steps...
    base.Terminate(dt); // then run the base logic
}
```

---

## Inheriting from Base Types (BCL)

```cs
// Extending a BCL type — selectively validating
public class NonNegativeList : ArrayList
{
    public NonNegativeList(params int[] numbers) => AddRange(numbers);

    public void Add(int number)
    {
        if (number >= 0) base.Add(number);
    }

    public void AddRange(ICollection<int> collection)
        => base.AddRange(collection.Where(n => n >= 0).ToArray());
}
```

---

## IComparable<T> — Sorting Custom Types

```cs
public class Person : IComparable<Person>
{
    public int Age { get; set; }

    public int CompareTo(Person other)
    {
        if (other.Age == Age)   return  0;
        if (other.Age > Age)    return -1;
        return 1;
    }
}

// Sort via Array.Sort or custom Sorter
Array.Sort(people, (x, y) => x.CompareTo(y));
```

---

## Related Notes

- [[Classes_Objects|Classes & Objects]]
- [[Interfaces|Interfaces]]
- [[Structs_Records|Structs & Records]]
