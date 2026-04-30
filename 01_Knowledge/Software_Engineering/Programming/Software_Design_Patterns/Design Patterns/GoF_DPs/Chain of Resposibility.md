---
tags:
aliases:
created: 2026-02-14 11:25:12
modified: 2026-02-23 20:19:45
visit-later: true
parent:
uid:
---
**Name**: Chain of Responsibility, Pipeline
**Description**: Chain handlers together and pass a request along until it is handled
**Goal**: Maximally decouple the handling of request from the requestor, allow runtime changes to request handling
___

![[Obsidian_Management/attachments/Pasted image 20260214112803.png|750]]

## C# Examples
- ASP.NET middleware
- MVC action filters
- Exception handling
- Logging systems

## Benefits
- Code triggering an action or event doesn't need to change with the way the event is handled 
- Dynamic addition of new kinds of handlers

## Drawbacks
- No Real guarantee of a handled event
- Can be difficult to debug some implementation

## Implementation Choices
- How the handler know about its successor:
	- Shared context
	- Call stack
	- UI Hierarchy
	- Simple reference
- The way in which the request a passed
	- Direct method call
	- Event Message


## Example: Exception Handling

```cs
using System;

namespace ChainOfResponsibility
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Type an int to divide Max Int By");
            try
            {
                LineReader.ReadLines();
            }
            catch (DivideByZeroException)
            {
                Console.WriteLine("Quit trying to divide by zero, you might  break something");
            }
        }
    }

    static class LineReader
    {
        public static void ReadLines()
        {
            while (true)
            {
                try
                {
                    TheGreatDivider.MaxIntDividedBy(Console.ReadLine());
                }
                catch (FormatException ex)
                {
                    Console.WriteLine("Caught:" + ex.Message);
                }
                catch (ArgumentException)
                {
                    Console.WriteLine("Enter A Number");
                }
            }
        }
    }

    static class TheGreatDivider
    {
        public static void MaxIntDividedBy(string number)
        {
            if (string.IsNullOrWhiteSpace(number))
                throw new ArgumentException("Nothing Entered", "number");
            Console.WriteLine(int.MaxValue / int.Parse(number));
        }
    }
}

```
