---
tags:
  - csharp/async
aliases:
  - async
  - await
  - Task
created: 2026-01-15
modified: 2026-04-30 17:38:09
---

# Async & Await

[[Concurrency_MOC|← Concurrency]]

---

## The Core Difference from Threads

> [!abstract] The Waiter Analogy
>
> | | Thread.Join | await |
> |---|---|---|
> | The waiter | Stands at the kitchen window, frozen | Takes another table's order while waiting |
> | The thread | **Blocked** — can't do anything else | **Released** — free to do other work |
> | Scalability | 1 thread per table → crashes at 50 tables | 1 thread handles 10 tables → stays fast |

- `Thread.Join()` → **blocks** the calling thread
- `await` → **releases** the calling thread; it resumes after the task completes

---

## Task Return Types

| Return Type | Meaning |
|---|---|
| `Task` | Async operation, no return value |
| `Task<int>` | Async operation returning `int` |
| `Task<(int min, int max)>` | Async operation returning a tuple |
| `async void` | Fire-and-forget (avoid except for event handlers) |

---

## Basic Pattern

```cs
static async Task Main(string[] args)
{
    // Start background task without awaiting — code continues immediately
    Task backgroundTask = StartJudgingAsync();

    while (true)
    {
        string input = Console.ReadLine();
        if (input == "exit") break;
        Console.WriteLine($"> You wrote: {input}");
    }
}

static async Task StartJudgingAsync()
{
    Random rng = new Random();
    while (true)
    {
        await Task.Delay(rng.Next(2000, 5000)); // release thread here
        Console.WriteLine("[Bot]: Yes, I agree completely!");
    }
}
```

---

## Waiting Patterns

```cs
// Wait for one
await task;

// Wait for all — all run in parallel, continues when all done
await Task.WhenAll(taskA, taskB, taskC);

// Wait for first — continues when any one finishes
Task<int> winner = await Task.WhenAny(taskA, taskB);

// BLOCKING wait (use only when you can't await — rare)
Task.WaitAll(taskA, taskB);    // blocks thread
int result = task.Result;      // blocks thread
```

> [!warning] **Fire and forget** — if you don't `await` a Task, it may get killed when the program exits.

---

## async All the Way Down

```cs
// WRONG — blocks thread, can cause deadlock in some contexts
public string GetData() => GetDataAsync().Result;

// RIGHT — propagate async up the call chain
public async Task<string> GetDataAsync()
{
    return await FetchFromApiAsync();
}
```

---

## Task.Run vs async Methods

```cs
// Task.Run — offloads CPU work to thread pool
Task<int> task = Task.Run(() => ExpensiveCalculation());

// async method — for I/O bound work (no thread pool needed)
public async Task<string> ReadFileAsync(string path)
{
    using var stream = File.OpenRead(path);
    return await new StreamReader(stream).ReadToEndAsync();
}
```

---

## Returning Values from Tasks

```cs
public static (int min, int max) FindLimits(int[] numbers, Solver solver)
{
    Task<int> minTask = solver.MinAsync(numbers);
    Task<int> maxTask = solver.MaxAsync(numbers);

    Task.WaitAll(minTask, maxTask); // blocking — only if can't use await

    return (minTask.Result, maxTask.Result);
}

// Async version (preferred)
public static async Task<(int min, int max)> FindLimitsAsync(int[] numbers, Solver solver)
{
    int min = await solver.MinAsync(numbers);
    int max = await solver.MaxAsync(numbers);
    return (min, max);
}
```

---

## Exception Handling in Async

```cs
// AggregateException wraps multiple task exceptions
try
{
    await Task.WhenAll(task1, task2);
}
catch (AggregateException ae)
{
    foreach (var ex in ae.InnerExceptions)
        Console.WriteLine(ex.Message);
}
```

---

## Related Notes

- [[Multithreading|Multithreading]]
- [[Cancellation_Tokens|Cancellation Tokens]]
- [[Producer_Consumer|Producer–Consumer Pattern]]
- [[../IO_FileSystem/File_IO|File I/O — Async Serialisation]]
