---
tags:
aliases:
created: 2026-02-12 14:41:34
modified: 2026-02-23 20:19:44
visit-later: true
parent:
uid:
---
**Name**: Command, Action, Transaction
**Description**: Representation actions or commands, as objects in their own right
**Goal**: Command objects simplify request queuing or logging and separate data concerns from actions
![[Obsidian_Management/attachments/Pasted image 20260212153053.png|500]]
- ! One of the rarer design patterns - tend to be complex generally avoidable. Better for more "disconnected" system.
## Benefits
- Invoker of action is decouples from handler
- testability
- Commands as first-class objects can be extended, serialised

## Drawbacks
- Adds significant complexed as not commonly used
- Can force to over optimise early
- Adds unnecessary / unndeed complexity
## Implementation choices
- Command complexity
- Queue Actions
- Undo / Redo Logic
- Transactions
- Composite Commands
```cs
using System;
using System.Collections.Generic;
using System.Linq;

namespace Command
{
    class Program
    {
        public static int x = 0;
        public static int y = 0;
        static void Main(string[] args)
        {
             //command, and boolean is true for invoke, and false for undo
            var commandList = new List<(ICommand, bool)>();

            Console.WriteLine("Use Arrows to add direction commands, and enter to run the command list");

            while (true)
            {
                var key = Console.ReadKey(true).Key;
                if (key == ConsoleKey.UpArrow)
                    commandList.Add((new UpCommand(), true));
                else if (key == ConsoleKey.DownArrow)
                    commandList.Add((new DownCommand(), true));
                else if (key == ConsoleKey.LeftArrow)
                    commandList.Add((new LeftCommand(), true));
                else if (key == ConsoleKey.RightArrow)
                    commandList.Add((new RightCommand(), true));
                else if (key == ConsoleKey.Backspace)
                {
                    var notUndoneCommands = commandList
                        .Where(c => c.Item2)
                        .SkipLast(commandList.Count(c => !c.Item2));

                    if (notUndoneCommands.Any())
                        commandList.Add((notUndoneCommands.Last().Item1, false));
                }
                else if (key == ConsoleKey.Enter)
                {
                    Console.WriteLine();

                    commandList.ForEach(c =>
                    {
                        if (c.Item2)
                            c.Item1.Invoke();
                        else
                            c.Item1.Undo();
                    });
                    
                    Console.WriteLine($": {x}, {y}");
                    
                    commandList.Clear();
                }

            }

        }
    }

    interface ICommand
    {
        void Invoke();
        void Undo();
    }

    class UpCommand : ICommand
    {
        public void Invoke()
        {
            Console.Write("Up ");
            Program.y++;
        }
        public void Undo()
        {
            Console.Write("Down ");
            Program.y--;
        }
    }
    class DownCommand : ICommand
    {
        public void Invoke()
        {
            Console.Write("Down ");
            Program.y--;
        }
        public void Undo()
        {
            Console.Write("Up ");
            Program.y++;
        }
    }
    class LeftCommand : ICommand
    {
        public void Invoke()
        {
            Console.Write("Left ");
            Program.x--;
        }
        public void Undo()
        {
            Console.Write("Right ");
            Program.x++;
        }
    }
    class RightCommand : ICommand
    {
        public void Invoke()
        {
            Console.Write("Right ");
            Program.x++;
        }
        public void Undo()
        {
            Console.Write("Left ");
            Program.x--;
        }
    }
}

```