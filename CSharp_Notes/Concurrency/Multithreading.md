---
tags:
  - csharp/async
aliases:
  - Threads
  - Multithreading
  - Race Conditions
created: 2026-01-23
modified: 2026-04-30 17:38:09
---

# Multithreading

[[Concurrency_MOC|← Concurrency]]

---

## Mental Model

| Concept | Analogy |
|---|---|
| **Process** | The Kitchen — owns memory and resources |
| **Thread** | The Chef — a unit of execution |
| **Core** | The Burner — physical hardware doing the work |

---

## Concurrency vs Parallelism

- **Concurrency** — taking turns very quickly (juggling)
- **Parallelism** — doing two things at the **exact same moment** (requires multiple physical cores)

---

## Thread Lifecycle

```cs
Thread threadA = new Thread(() =>
{
    for (int i = 0; i < 100; i++)
    {
        sharedCounter++;
        Console.Write($"A{sharedCounter} ");
        Thread.Sleep(10); // artificial delay — forces OS context switch
    }
});

threadA.Start();

// Join blocks the calling thread until threadA finishes
// Does NOT stop threadA or other threads from running
threadA.Join();
```

### Foreground vs Background Threads

| | Foreground | Background |
|---|---|---|
| App stays alive? | ✅ Until this thread finishes | ❌ Killed when main thread exits |
| Default | ✅ | ❌ |
| How to set | (default) | `thread.IsBackground = true;` |

```cs
threadC.IsBackground = true;
threadC.Start();
```

---

## Race Conditions

Occur when multiple threads read and write shared data simultaneously.

```cs
// UNSAFE: counter++ is three CPU steps (Read, Add, Write)
// Another thread can "get between" them → increments are lost
sharedCounter++;
```

### Fix 1: `Interlocked` (best for simple math)

```cs
// Atomic — physically impossible to interrupt
Interlocked.Increment(ref sharedCounter);
Interlocked.Decrement(ref sharedCounter);
Interlocked.Add(ref sharedCounter, 5);
```

**Why prefer over `lock` for counters:**
- Faster than a full lock
- No deadlock risk (no "key" to hold)
- Works across both `Thread` and `Task`

### Fix 2: `lock`

```cs
private readonly object _lockObj = new object();

lock (_lockObj)
{
    sharedCounter++; // only one thread at a time enters this block
}
```

### Fix 3: Thread-Safe Collections

```cs
using System.Collections.Concurrent;

ConcurrentQueue<int>      queue = new();
ConcurrentDictionary<K,V> dict  = new();
ConcurrentBag<T>          bag   = new();
```

---

## Accessing Thread Identity

```cs
Console.WriteLine($"Thread ID: {Thread.CurrentThread.ManagedThreadId}");
```

---

## Thread vs Task (Comparison)

| Action | `Thread` (traditional) | `Task` / `async` (modern) |
|---|---|---|
| Start work | `thread.Start()` | `var t = Task.Run(...)` |
| Pause | `Thread.Sleep(10)` | `await Task.Delay(10)` |
| Wait for one | `thread.Join()` | `await task` |
| Wait for group | `.Join()` each | `await Task.WhenAll(...)` |
| Block everything | `.Join()` | `Task.WaitAll(...)` |

> [!tip] **When to use which:**
> - **Threads** → CPU-heavy work (rendering, number crunching)
> - **async/await** → I/O-bound waiting (files, APIs, databases)

---

## SemaphoreSlim (async-compatible lock)

Use when you need to "wait" while holding access to a limited resource.

```cs
SemaphoreSlim sem = new SemaphoreSlim(1, 1);

await sem.WaitAsync();
try { /* critical section */ }
finally { sem.Release(); }
```

---

## Related Notes

- [[Async_Await|Async & Await]]
- [[Cancellation_Tokens|Cancellation Tokens]]
- [[Producer_Consumer|Producer–Consumer Pattern]]
- [[../Data_Structures/Collections|Collections — Concurrent Types]]
