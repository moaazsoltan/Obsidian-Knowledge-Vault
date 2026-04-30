---
tags:
  - csharp/oop
aliases:
  - Polymorphism
  - Runtime Dispatch
  - Type Testing
created: 2026-04-30
modified: 2026-04-30 17:38:09
---

# Polymorphism

[[OOP_MOC|← OOP]]

---

## The Core Idea

> Polymorphism means: **one variable type, many possible behaviours at runtime.**
>
> Declare a variable as `Employee`. At runtime it could be a `Manager`, `ShiftWorker`, or any other subclass — and calling a method will dispatch to the actual type's implementation.

---

## virtual / override — The Dispatch Mechanism

```cs
public abstract class Employee
{
    public virtual void Terminate(DateTime date)
    {
        Console.WriteLine("Employee terminated");
        EndDate = date;
    }

    public abstract bool ProcessPayroll(); // must override
}

public class Manager : Employee
{
    public override bool ProcessPayroll()
    {
        Console.WriteLine("Manager payroll");
        return true;
    }

    public override void Terminate(DateTime date)
    {
        Console.WriteLine("Manager-specific steps...");
        base.Terminate(date); // run base logic too
    }
}
```

```cs
// Declared as Employee, actual type is Manager
Employee emp = new Manager();
emp.ProcessPayroll(); // → calls Manager's version (polymorphism)
emp.Terminate(DateTime.Now); // → calls Manager's override
```

---

## override vs new — The Critical Difference

`new` **hides** the base member rather than overriding it — the polymorphism chain breaks.

```cs
public class ShiftWorker : Employee
{
    public override bool ProcessPayroll() { ... } // participates in polymorphism ✅

    public new bool IsActive()  // hides Employee.IsActive ❌
    {
        return false;
    }
}

Employee sw = new ShiftWorker();
sw.ProcessPayroll(); // → ShiftWorker version ✅
sw.IsActive();       // → Employee version ❌ (ShiftWorker's hidden method not called)
```

> [!important] `new` breaks the polymorphism chain. Use `override` unless you explicitly want to hide.

---

## Type Testing at Runtime

```cs
Employee emp = GetEmployee(); // runtime type unknown

// Check type
if (emp is Manager mgr)
{
    Console.WriteLine($"Manages {mgr.NumberOfDirectReports} people");
}

// Switch expression
string role = emp switch
{
    Manager m      => $"Manager with {m.NumberOfDirectReports} reports",
    ShiftWorker sw => "Shift worker",
    _              => "Unknown role"
};
```

---

## Casting

```cs
// Unsafe cast — throws InvalidCastException if wrong type
Manager mgr = (Manager)emp;

// Safe cast — returns null if wrong type
Manager? mgr = emp as Manager;
if (mgr != null) { ... }

// Prefer 'is' pattern matching over 'as' — handles null in one step
if (emp is Manager m) { ... }
```

---

## Related Notes

- [[Inheritance|Inheritance & Abstract Classes]]
- [[Interfaces|Interfaces]]
- [[../Basics/Pattern_Matching|Pattern Matching]]
