---
tags:
  - csharp/async
aliases:
  - CancellationToken
  - CancellationTokenSource
created: 2026-02-09
modified: 2026-04-30 17:38:09
---

# Cancellation Tokens

[[Concurrency_MOC|← Concurrency]]

---

## Concept

A `CancellationToken` is a **signal** passed into async operations so they can check: "should I stop?"

- `CancellationTokenSource` — the **signal tower** (you control it)
- `CancellationToken` — the **receiver** passed into methods

---

## Basic Usage

```cs
// Create source with automatic timeout
using CancellationTokenSource cts = new CancellationTokenSource();
cts.CancelAfter(2000); // auto-cancel after 2 seconds

// Pass the token into tasks
Task producer = DownloadFiles(cts.Token);
Task consumer = SaveToDisk(cts.Token);

await Task.WhenAll(producer, consumer);
```

---

## Checking for Cancellation

```cs
private static async Task DownloadFiles(CancellationToken token)
{
    for (int i = 1; i <= 10; i++)
    {
        // Option 1: manual check
        if (token.IsCancellationRequested)
        {
            Console.WriteLine("Download aborted");
            break;
        }

        _diskQueue.Enqueue($"Data_Chunk_{i}.zip");
        Console.WriteLine($"[Network] Downloaded Chunk #{i}");

        // Option 2: pass token to delay — throws OperationCanceledException on cancel
        await Task.Delay(500, token);
    }
}
```

---

## Consumer with Cancellation

```cs
private static async Task SaveToDisk(CancellationToken token)
{
    while (!token.IsCancellationRequested || !_diskQueue.IsEmpty)
    {
        if (_diskQueue.TryDequeue(out var file))
        {
            Console.WriteLine($"[Disk] Saving {file}...");
            await Task.Delay(300);
        }
        else if (token.IsCancellationRequested && _diskQueue.IsEmpty)
        {
            break; // cancelled AND nothing left — shut down
        }
        else
        {
            await Task.Delay(100); // idle wait
        }
    }
    Console.WriteLine("[Disk] Worker shutting down.");
}
```

---

## Manual Cancellation

```cs
cts.Cancel(); // trigger immediately
```

---

## ThrowIfCancellationRequested

```cs
// Throws OperationCanceledException — cleaner than manual break
token.ThrowIfCancellationRequested();
```

---

## Related Notes

- [[Async_Await|Async & Await]]
- [[Multithreading|Multithreading]]
- [[Producer_Consumer|Producer–Consumer Pattern]]
