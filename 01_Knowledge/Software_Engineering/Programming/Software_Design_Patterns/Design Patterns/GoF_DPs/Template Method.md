---
tags:
aliases:
created: 2026-01-03 22:43:27
modified: 2026-02-09 14:21:14
visit-later: true
parent:
uid:
---
> **Intent:** Define the skeleton of an algorithm in an operation, deferring some steps to subclasses. Template Method lets subclasses redefine certain steps of an algorithm without changing the algorithm’s structure

> **Anatomy:** 
> - Templates Methods are built using an Base Classes.
> - The main (base) function will be designed as a concrete component.
> - Concrete component and decorator classes are derived from the same base class named *Component*.
> - Decorator methods determine order, whether execution is before or after the original function call.

> **Functionality**: Create an abstract class that represents both the original class and the new functions to be added to the class. In the decorators, place the new function calls before or after the trailing calls to get the correct order.
> - A list (chain) of decorator objects and a concrete component will be created in the desired order.
> - The client object will call the first object in the chain. Then each object will invoke the next object in the list
> - Each chain starts with a Component (a Concrete Component or a Decorator).
> - Each Decorator is followed either by another Decorator or by the original *ConcreteComponent*.
> - A Concrete Component always ends the chain.
> - The client object will get the address of the first object in the chain.



> [!abstract]
> A template method is primarily a base class with 3 classifications of methods (The template Method, Hooks and primitive Operations). By combining that structure we are able to build some flexibility in inheritance as some some classes might have different implementations for the same unified processes (Template Method)

> Intent:
> - Define the skeleton of an algorithm, deferring some steps to subclasses. Subclasses can redefine specific steps of an algorithm without changing the algorithm's structure.
> - The base class declares the algorithm 'placeholders', and derived classes implement the
placeholders.
```cs
abstract class Report
{
    public void Create()
    {
        LoadData();        // primitive (must)
        if (IncludeSummary())  // hook (optional decision)
            PrintSummary();    // hook (optional extra step)
        PrintBody();       // primitive (must)
    }

    protected abstract void LoadData();   // primitive: must implement
    protected abstract void PrintBody();  // primitive: must implement

    protected virtual bool IncludeSummary() => false; // hook: optional
    protected virtual void PrintSummary() { }         // hook: optional
}
```
![[Obsidian_Management/attachments/Pasted image 20260103230601.png|750]]