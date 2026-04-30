---
tags:
aliases:
created: 2026-01-15 04:45:30
modified: 2026-02-17 11:15:34
visit-later: true
parent:
uid:
---
```cs
using System;
using System.Threading.Tasks;

class Program
{
    static async Task Main(string[] args)
    {
        Console.WriteLine("Type anything you want. The bot is listening (and judging)...");
        Console.WriteLine("Type 'exit' to quit.");
        Console.WriteLine("------------------------------------------------");

        // 1. Start the background task.
        // We capture the Task object, but we do NOT 'await' it here.
        // This allows the code to continue to the 'while' loop immediately.
        Task backgroundListener = StartJudgingAsync();

        // 2. The Main thread allows you to type freely while the other task runs.
        while (true)
        {
            string input = Console.ReadLine();

            if (input == "exit") break;

            Console.WriteLine($"   > You wrote: {input}");
        }
    }

    static async Task StartJudgingAsync()
    {
        Random random = new Random();

        // This runs forever (until the program closes)
        while (true)
        {
            // 3. Wait for a random time between 2 and 5 seconds.
            // 'await' releases the thread here so the User can keep typing in Main.
            int delay = random.Next(2000, 5000);
            await Task.Delay(delay);

            // 4. Randomly pick a response
            bool agree = random.Next(0, 2) == 0;

            if (agree)
            {
                Console.WriteLine("\n[Bot]: Yes, I agree completely!");
            }
            else
            {
                Console.WriteLine("\n[Bot]: No, I don't agree with that.");
            }
        }
    }
}
```