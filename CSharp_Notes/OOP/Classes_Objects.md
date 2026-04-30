---
tags:
  - csharp/oop
aliases:
  - Classes
  - Objects
  - Properties
created: 2025-12-10
modified: 2026-04-30 17:38:09
---

# Classes & Objects

[[OOP_MOC|← OOP]]

---

## Class Anatomy

```cs
public class Book
{
    // Private backing field
    private string _name;

    // Constructor
    public Book(string name, string author, int pages)
    {
        _name  = name;
        Author = author;
        Pagecount = pages;
    }

    // Property with backing field
    public string Name
    {
        get { return _name; }
        set { _name = value; }
    }

    // Expression-bodied property
    public string Author { get => _author; set => _author = value; }

    // Auto-property (compiler generates backing field)
    public string ISBN { get; set; }

    // Computed / read-only property
    public string Description => $"{Name} by {Author}, {Pagecount} pages";
}
```

---

## Object Initialisation

Two ways to set properties after construction:

```cs
// 1. Constructor
var emp = new Employee("Ada", "Lovelace", 1);

// 2. Object Initializer (uses default constructor, then sets properties)
var emp2 = new Employee
{
    FirstName = "Ada",
    LastName  = "Lovelace",
    Id        = 1
};
```

> [!important] Initialiser assignments run **after** the constructor. If the constructor sets `Name = "Default"` and the initialiser sets `Name = "Ada"`, the final value is `"Ada"`.

---

## Properties — Setters & Access

```cs
// read/write — public
public int Value { get; set; }

// read-only from outside, settable inside class
public int Value { get; private set; }

// init-only — only settable during object initialisation
public int Value { get; init; }

// write-only (rare)
public int Value { set => this.value = value; }
```

### Which allow external writes?

| Property | `myObj.Value = 1` allowed? |
|---|---|
| `{ get; set; }` | ✅ |
| `{ get; private set; }` | ❌ (outside class) |
| `{ get; init; }` | ✅ only during `new MyClass { Value = 1 }` |
| `{ get; }` | ❌ |
| `{ private get; set; }` | ✅ (write allowed, read blocked outside) |

---

## ToString Override

```cs
public override string ToString() => $"Book: {Name} by {Author}";

// Overloaded (NOT override — no polymorphism)
public string ToString(char format)
{
    return format switch
    {
        'B' => $"Book: {Name}:{Author}",
        'F' => $"Book: {Name} by {Author} is {Pagecount} pages",
        _   => ToString()
    };
}
```

---

## Constructor Patterns

```cs
public class Employee
{
    // Constructor chaining
    public Employee() : this("Unknown", "Unknown", 0) { }

    public Employee(string firstName, string lastName, int empId = 0)
    {
        FirstName = firstName;
        LastName  = lastName;
        Id        = empId;
    }

    public string FirstName { get; set; }
    public string LastName  { get; set; }
    public int    Id        { get; set; }
}
```

---

## Equality: Class vs Struct vs Record

```cs
// Class — reference equality by default
CPoint p1 = new CPoint { X = 7, Y = 3 };
CPoint p2 = p1;           // same reference
CPoint p3 = new CPoint { X = 7, Y = 3 };
Console.WriteLine(p1 == p2); // True  (same ref)
Console.WriteLine(p1 == p3); // False (different ref, same values)

// Struct — value equality (can override ==)
SPoint s1 = new SPoint { X = 7, Y = 3 };
SPoint s2 = new SPoint { X = 7, Y = 3 };
Console.WriteLine(s1 == s2); // True (if == overridden)

// Record — value equality by default
RPoint r1 = new RPoint(7, 3);
RPoint r2 = new RPoint(7, 3);
Console.WriteLine(r1 == r2); // True
```

---

## Related Notes

- [[Inheritance|Inheritance & Abstract Classes]]
- [[Interfaces|Interfaces]]
- [[Structs_Records|Structs & Records]]
- [[Static_Classes|Static Classes]]
