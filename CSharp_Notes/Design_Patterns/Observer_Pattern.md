---
tags:
  - csharp/patterns
aliases:
  - Observer Pattern
  - Events
  - Delegates
  - INotifyPropertyChanged
  - Publish Subscribe
created: 2026-01-24
modified: 2026-04-30 17:38:09
---

# Observer Pattern

[[Design_Patterns_MOC|← Design Patterns]]

---

## One-Page Mental Map

> [!abstract] The Idea
> **Observer (publish/subscribe)** = "When X happens, notify interested parties without tight coupling."
>
> - **Subject / Publisher** — knows when something happened
> - **Observer / Subscriber** — reacts to it
> - **Notification** — the callback mechanism

### The C# Building Blocks

| Mechanism | What it is |
|---|---|
| **Delegate** | Typed function reference — a callback signature |
| **Event** | Delegate + subscription rules (multicast, only publisher can raise) |
| **INotifyPropertyChanged** | Specific .NET observer contract for UI/data-binding |

---

## 1. Delegates (foundation)

```cs
public delegate void TempHandler(float temp);

public class Demo
{
    public static void Main()
    {
        TempHandler h = Console.WriteLine; // method group → delegate
        h(21.5f);
    }
}
```

**Key thought:** "I can store/call this function later."

---

## 2. Events (delegate + encapsulation)

Outsiders can only `+=` / `-=`. Only the declaring class can raise (invoke).

```cs
public class Sensor
{
    public event Action<float>? TemperatureChanged;

    public void Read(float temp)
        => TemperatureChanged?.Invoke(temp); // only publisher can raise
}

var s = new Sensor();
s.TemperatureChanged += t => Console.WriteLine($"Temp: {t}");
s.Read(10);
s.Read(20);
```

**Key thought:** "Other code can subscribe, but only I can fire it."

---

## 3. The .NET Event Pattern (standard convention)

Use this when you want ".NET-style events" compatible with libraries and UI frameworks.

> [!abstract] Mental Model: The Press Release
> - **Envelope (`EventArgs`)** — data container holding the "news"
> - **Reporter (`EventHandler<T>`)** — the standard voice
> - **Source (`sender`)** — the object where the news happened
> - **Megaphone (`OnEventName`)** — the safe broadcast method

### Checklist
- [ ] Events are verbs: `Changed`, `Started`, `Closing`
- [ ] Data inherits from `EventArgs`
- [ ] Always pass `this` as sender in `Invoke`
- [ ] Always use null-conditional `?.`

### Template

```cs
// 1. The data envelope
public sealed class TemperatureChangedEventArgs : EventArgs
{
    public float Temperature { get; }
    public DateTime Time { get; }

    public TemperatureChangedEventArgs(float temperature, DateTime time)
        => (Temperature, Time) = (temperature, time);
}

// 2. The publisher
public class TemperatureSensor
{
    public event EventHandler<TemperatureChangedEventArgs>? TemperatureChanged;

    public void ReadNewTemp(float newTemp)
    {
        var args = new TemperatureChangedEventArgs(newTemp, DateTime.Now);
        OnTemperatureChanged(args);
    }

    // Protected virtual — derived classes can add logic or silence the event
    protected virtual void OnTemperatureChanged(TemperatureChangedEventArgs e)
        => TemperatureChanged?.Invoke(this, e);
}

// 3. Subscribers
public class Display
{
    public void UpdateScreen(object? sender, TemperatureChangedEventArgs e)
        => Console.WriteLine($"[Display] Temp: {e.Temperature} at {e.Time:T}");
}

public class Fan
{
    private int _speed;

    public void UpdateFan(object? sender, TemperatureChangedEventArgs e)
    {
        _speed = e.Temperature <= 10 ? 0
              : e.Temperature <= 20 ? 5
              : 10;
        Console.WriteLine($"[Fan] Speed: {_speed}");
    }
}

// 4. Wiring
var sensor  = new TemperatureSensor();
var display = new Display();
var fan     = new Fan();

sensor.TemperatureChanged += display.UpdateScreen;
sensor.TemperatureChanged += fan.UpdateFan;

sensor.ReadNewTemp(10f);
sensor.ReadNewTemp(20.5f);

sensor.TemperatureChanged -= fan.UpdateFan; // unsubscribe
sensor.ReadNewTemp(30f);                    // only display gets this
```

---

## 4. INotifyPropertyChanged (UI/data-binding)

> **Use when:** the UI should update when a property changes (WPF, MAUI, Xamarin).
> **Do NOT use for:** domain events like "Order created".

```cs
public class RandomVm : INotifyPropertyChanged
{
    private float _randomNumber;
    public event PropertyChangedEventHandler? PropertyChanged;

    public float RandomNumber
    {
        get => _randomNumber;
        private set
        {
            _randomNumber = value;
            OnPropertyChanged(nameof(RandomNumber)); // nameof — no magic strings
        }
    }

    private void OnPropertyChanged(string propertyName)
        => PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
}

// Subscriber
public class Display
{
    public void OnPropertyChanged(object? sender, PropertyChangedEventArgs e)
    {
        if (e.PropertyName == nameof(RandomVm.RandomNumber) && sender is RandomVm vm)
            Console.WriteLine($"Display: RandomNumber changed to {vm.RandomNumber}");
    }
}
```

---

## 5. Two Implementation Approaches

### Option A — C# Events (classic Observer)

```cs
public sealed class OrderService : IOrderService
{
    public delegate void OrderCreatedEvent(int userId);
    public event OrderCreatedEvent? OrderCreated;

    public async Task CreateOrder(int customerId)
    {
        await Task.Delay(1); // pretend SaveChangesAsync
        OrderCreated?.Invoke(customerId);
    }
}

// DI wiring — factory approach
services.AddTransient<IOrderService>(sp =>
{
    var os = new OrderService();
    os.OrderCreated += sp.GetRequiredService<IUserNotifier>().NotifyUser;
    return os;
});
```

**Pros:** canonical C# style, clear subscribe → invoke flow, good for learning
**Cons:** instance-bound (must subscribe to the exact same instance that raises)

### Option B — DI Observer List (pragmatic)

```cs
public interface IOrderCreatedObserver { void OnOrderCreated(int customerId); }

public sealed class OrderService : IOrderService
{
    private readonly IEnumerable<IOrderCreatedObserver> _observers;
    public OrderService(IEnumerable<IOrderCreatedObserver> observers) => _observers = observers;

    public async Task CreateOrder(int customerId)
    {
        await Task.Delay(1);
        foreach (var o in _observers) o.OnOrderCreated(customerId);
    }
}

// DI registration — just add new implementations
services.AddTransient<IOrderCreatedObserver, EmailOrderObserver>();
services.AddTransient<IOrderCreatedObserver, TestOrderObserver>();
services.AddTransient<IOrderService, OrderService>();
```

**Pros:** no subscription lifetime pitfalls, easy to test, add new observers by registering
**Cons:** less "textbook" — doesn't look like explicit subscribe/unsubscribe

---

## 6. Decision Guide

| Use | When |
|---|---|
| `INotifyPropertyChanged` | Building view-models for UI binding |
| **Option A (events)** | Classic C# Observer, you control wiring, learning delegates/events |
| **Option B (DI list)** | DI/service architecture, easier testing, "add by registering" |

---

## 7. Memory Leaks

> [!warning] Events hold **strong references** to subscribers. If the publisher outlives the subscriber and you never unsubscribe, the subscriber can't be GC'd.

**The rule:** leaks happen when the **publisher outlives the subscriber** and you don't detach.

### Fixes

```cs
// Fix 1 — Unsubscribe explicitly
publisher.Event -= subscriber.Handler;

// Fix 2 — IDisposable pattern (best for DI/using)
public sealed class TemperatureDisplay : IDisposable
{
    private readonly TemperatureSensor _sensor;

    public TemperatureDisplay(TemperatureSensor sensor)
    {
        _sensor = sensor;
        _sensor.TemperatureChanged += OnTemperatureChanged;
    }

    private void OnTemperatureChanged(object? sender, TemperatureChangedEventArgs e)
        => Console.WriteLine($"Display sees: {e.Temperature}");

    public void Dispose()
        => _sensor.TemperatureChanged -= OnTemperatureChanged; // clean up
}

// Usage — using ensures Dispose() is called
using var display = new TemperatureDisplay(sensor);
```

### Leak Summary Table

| Mechanism | Can leak? | Fix |
|---|---|---|
| C# events (EventHandler<T>) | ✅ Yes | Unsubscribe `-=` or IDisposable |
| Custom delegate event | ✅ Yes | Same |
| INotifyPropertyChanged | ✅ Yes | Binding auto-detach or WeakEventManager (WPF) |
| DI observer list | ⚠️ Usually not | Rely on DI lifetimes |

---

## 8. Quick Vocabulary Recap

| Term | Meaning |
|---|---|
| Observer | Pattern (the idea) |
| Delegate | Typed callback reference |
| Event | Safe multicast callback API |
| EventArgs pattern | .NET convention for events |
| INotifyPropertyChanged | UI-focused property-change observer contract |
| DI | Injecting dependencies from outside; container optional |

---

## Related Notes

- [[../Functions_Delegates/Delegates_Actions_Funcs|Delegates, Actions & Funcs]]
- [[../OOP/Interfaces|Interfaces — INotifyPropertyChanged]]
- [[../IO_FileSystem/File_IO|File I/O — Observer example (ListReader/FileWriter)]]
