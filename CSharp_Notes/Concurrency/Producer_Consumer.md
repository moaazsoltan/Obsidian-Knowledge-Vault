---
tags:
  - csharp/async
  - csharp/patterns
aliases:
  - Producer Consumer
  - ConcurrentQueue
created: 2026-01-23
modified: 2026-04-30 17:38:09
---

# Producer–Consumer Pattern

[[Concurrency_MOC|← Concurrency]]

---

## Overview

One task **produces** work items into a shared queue. One or more tasks **consume** them.

The shared queue is always a `ConcurrentQueue<T>` — thread-safe by design.

---

## Minimal Template

```cs
ConcurrentQueue<int> workQueue = new ConcurrentQueue<int>();
bool isProductionFinished = false;

// Producer
Task producer = Task.Run(async () =>
{
    for (int i = 1; i <= 50; i++)
    {
        workQueue.Enqueue(i);
        await Task.Delay(50);
    }
    isProductionFinished = true;
});

// Consumer(s)
Task consumer = Task.Run(async () =>
{
    while (!isProductionFinished || !workQueue.IsEmpty)
    {
        if (workQueue.TryDequeue(out int job))
        {
            Console.WriteLine($"Processing job #{job}");
            await Task.Delay(150); // simulate work
        }
        else
        {
            await Task.Delay(10); // idle — wait for more items
        }
    }
});

await producer;
await consumer;
```

---

## Pizza Shop — Multi-Consumer Example

```cs
public class PizzaShop
{
    private static ConcurrentQueue<string> _orderQueue = new();
    private static bool _customerIsDone = false;

    public static async Task RunShop()
    {
        Task customerTask = Task.Run(CustomerOrdersPizzas);

        Task chef1 = ChefWorks("Mario");
        Task chef2 = ChefWorks("Luigi");
        Task chef3 = ChefWorks("Peach");

        await customerTask;
        _customerIsDone = true;

        await Task.WhenAll(chef1, chef2, chef3);
        Console.WriteLine("Shop is closed. All orders delivered!");
    }

    private static async Task CustomerOrdersPizzas()
    {
        for (int i = 1; i <= 10; i++)
        {
            _orderQueue.Enqueue($"Pizza #{i}");
            Console.WriteLine($"[Customer] Ordered Pizza #{i}");
            await Task.Delay(200);
        }
    }

    private static async Task ChefWorks(string name)
    {
        while (!_customerIsDone || !_orderQueue.IsEmpty)
        {
            if (_orderQueue.TryDequeue(out string pizza))
            {
                Console.WriteLine($"--> {name} cooking {pizza}...");
                await Task.Delay(1000);
                Console.WriteLine($"<-- {name} finished {pizza}!");
            }
            else
            {
                await Task.Delay(50); // idle poll
            }
        }
        Console.WriteLine($"{name} is going home.");
    }
}
```

---

## Key Rules

- Always use `ConcurrentQueue<T>` — never a plain `Queue<T>` across threads
- Use `TryDequeue` — never `Dequeue` (it throws if empty)
- The consumer loop condition should be `!isDone || !queue.IsEmpty` — drain remaining items after producer finishes
- Propagate cancellation via `CancellationToken` for clean shutdown → see [[Cancellation_Tokens]]

---

## Related Notes

- [[Async_Await|Async & Await]]
- [[Multithreading|Multithreading]]
- [[Cancellation_Tokens|Cancellation Tokens]]
- [[../Data_Structures/Collections|Collections — Concurrent Types]]
