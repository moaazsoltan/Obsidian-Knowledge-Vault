---
tags:
aliases: b4cf4564-58eb-45a8-bd67-e084195cfbdb
created: 2025-08-11 00:23:09
modified: 2026-02-17 11:15:44
visit-later: true
parent:
---
# Classes_&_Objects

```cs
using System;

namespace MyProject
{
    class Book
    {
        private string _title;
        private string _author;
        private int _pages;

        public string Title
        {
            get => _title;
            set => _title = value;
        }

        public string Author
        {
            get => _author;
            private set => _author = value;
        }

        public int Pages
        {
            get => _pages;
            private set => _pages = value < 0 ? 0 : value;
        }

        public Book(string title, string author, int pages)
        {
            Title = title;
            Author = author;
            Pages = pages;
            DisplayInfo();
        }

        public void DisplayInfo()
        {
            Console.WriteLine($"Title: {Title}");
            Console.WriteLine($"Author: {Author}");
            Console.WriteLine($"Pages: {Pages}");
        }
    }
}

```

## gets and setters
### Short hand form
```cs
private int _otherProperty;
private string _OtherProperty
get { return _otherProperty;}
set {_otherPrperty = value;}
```
### Restrictive access modifiers can be added to setters and getters
```cs
public string MyProperty{get; set;}
public int OtherProperty {get; private set;}
```

### Read Only property
```cs
public string MyProperty => "VALUE";
// The above is equivilent to

public string MyPropertyA
{
	get {
		return "VALUE"

	}
}
```

## Constructors and Destructors
```cs
public MyClass(string ValueA) 
{
	ValueA = ValueA;
}
// deconstructor
public void Decontrust( out string ValueA) 
{
valueA = this.ValueA;
}
```

#### Deconstruction
In C#, _deconstruction_ is just a tidy way to **pull a value apart into pieces** and assign those pieces to variables.
```cs
var (x, y) = point;
```

the compiler looks for a method named **`Deconstruct`** on `point`’s type (or an _extension_ method in scope) with `out` parameters:
```cs
void Deconstruct(out int x, out int y);
```
## Class Instances
```cs
// construct
var istance = new MyClass("one", "two");

// deconstruct
var (one, two) = instance
```