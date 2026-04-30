---
tags:
  - csharp/memory
aliases:
  - GC
  - Garbage Collection
  - IDisposable
  - using statement
created: 2026-04-30
modified: 2026-04-30 17:38:09
---

# Garbage Collection & IDisposable

[[Memory_Performance_MOC|← Memory & Performance]]

---

## How the GC Works

The CLR's GC automatically reclaims heap memory for objects with no remaining references. It uses a **generational** model to optimise collection frequency.

### Generations

| Generation | What's there | Collected |
|---|---|---|
| Gen 0 | Newly allocated objects | Most frequently |
| Gen 1 | Survived one GC | Less often |
| Gen 2 | Long-lived objects | Least often |

```cs
// Manual trigger — debugging only, never in production
GC.Collect();
GC.WaitForPendingFinalizers();
```

> [!warning] Calling `GC.Collect()` in production disrupts the GC's optimisation heuristics. Let it run on its own schedule.

---

## IDisposable — Deterministic Cleanup

The GC doesn't know about unmanaged resources (file handles, DB connections, network streams). Implement `IDisposable` to clean them up explicitly.

```cs
public class FileProcessor : IDisposable
{
    private FileStream _stream;
    private bool _disposed = false;

    public FileProcessor(string path)
        => _stream = File.OpenRead(path);

    public void Dispose()
    {
        if (!_disposed)
        {
            _stream?.Dispose();
            _disposed = true;
        }
        GC.SuppressFinalize(this); // tell GC finaliser is not needed
    }
}

// Always use 'using' — guarantees Dispose() even if an exception is thrown
using var processor = new FileProcessor("data.csv");
```

---

## using Statement

```cs
// Block form — Dispose() called at closing brace even if exception thrown
using (var stream = File.OpenRead(path))
{
    // use stream here
}

// Declaration form (C# 8+) — disposed at end of enclosing scope
using var stream = File.OpenRead(path);
```

---

## Memory Leak: Event Subscriptions

> [!warning] Events hold **strong references** to subscribers. If the publisher outlives the subscriber and you never unsubscribe, the subscriber cannot be GC'd.

```cs
// Fix 1 — Unsubscribe explicitly
publisher.Event -= subscriber.Handler;

// Fix 2 — IDisposable pattern (best for DI / using)
public sealed class TemperatureDisplay : IDisposable
{
    private readonly TemperatureSensor _sensor;

    public TemperatureDisplay(TemperatureSensor sensor)
    {
        _sensor = sensor;
        _sensor.TemperatureChanged += OnTemperatureChanged;
    }

    private void OnTemperatureChanged(object? sender, TemperatureChangedEventArgs e)
        => Console.WriteLine($"Display: {e.Temperature}");

    public void Dispose()
        => _sensor.TemperatureChanged -= OnTemperatureChanged; // clean up
}

using var display = new TemperatureDisplay(sensor); // Dispose() unsubscribes
```

---

## Related Notes

- [[References_And_Copies|References, Copies & Stack vs Heap]]
- [[Optimization_Tips|Optimisation Tips]]
- [[../Design_Patterns/Observer_Pattern#7. Memory Leaks|Observer Pattern — Memory Leaks]]
