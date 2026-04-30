---
tags:
  - csharp/delegates
aliases:
  - Events
  - event keyword
  - INotifyPropertyChanged
created: 2026-04-30
modified: 2026-04-30 17:38:09
---

# Events

[[Functions_Delegates_MOC|← Functions & Delegates]]

---

## What is an Event?

> An `event` is a delegate with **restricted access**. Subscribers outside the class can only `+=` or `-=`. Only the declaring class can invoke (raise) it.

```cs
public class Sensor
{
    public event Action<float>? TemperatureChanged; // event declaration

    public void Read(float temp)
        => TemperatureChanged?.Invoke(temp); // only this class can call Invoke
}

var s = new Sensor();
s.TemperatureChanged += t => Console.WriteLine($"Temp: {t}"); // ✅ subscribe
s.TemperatureChanged -= handler;                               // ✅ unsubscribe
// s.TemperatureChanged(10f);                                  // ❌ can't invoke from outside
```

---

## The Standard .NET Event Pattern

When you need compatibility with libraries, UI frameworks, or want to pass structured data alongside the event, use the full pattern.

> [!abstract] Mental Model: The Press Release
> - **`EventArgs` subclass** — the data envelope holding the news
> - **`EventHandler<T>`** — the standard delegate signature
> - **`sender`** — the object that raised the event
> - **`OnEventName` method** — the protected broadcast point (virtual so subclasses can intercept)

### Checklist
- [ ] Event names are verbs: `Changed`, `Started`, `Closing`
- [ ] Data class inherits from `EventArgs`
- [ ] Always pass `this` as sender in `Invoke`
- [ ] Always use null-conditional `?.` when invoking

### Template

```cs
// 1. The data envelope
public sealed class TemperatureChangedEventArgs : EventArgs
{
    public float Temperature { get; }
    public DateTime Time     { get; }

    public TemperatureChangedEventArgs(float temp, DateTime time)
        => (Temperature, Time) = (temp, time);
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

    // Protected virtual — subclasses can add logic or silence the event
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

sensor.ReadNewTemp(10f);  // both subscribers notified
sensor.TemperatureChanged -= fan.UpdateFan; // unsubscribe
sensor.ReadNewTemp(30f);  // only display notified
```

---

## INotifyPropertyChanged (UI / data-binding)

Used when a UI layer needs to react automatically when a property changes — common in WPF, MAUI, Xamarin.

```cs
public class Solution : INotifyPropertyChanged
{
    private float _randomNumber;
    public event PropertyChangedEventHandler? PropertyChanged;

    public float RandomNumber
    {
        get => _randomNumber;
        private set
        {
            _randomNumber = value;
            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(RandomNumber)));
        }
    }
}

// Subscriber
public class Display
{
    public void OnPropertyChanged(object? sender, PropertyChangedEventArgs e)
    {
        if (e.PropertyName == nameof(Solution.RandomNumber) && sender is Solution sol)
            Console.WriteLine($"Display: new value is {sol.RandomNumber}");
    }
}

// Wiring
var solution = new Solution();
var display  = new Display();
solution.PropertyChanged += display.OnPropertyChanged;
```

> [!tip] Use `nameof(PropertyName)` rather than a raw string — refactoring-safe and avoids typos.

---

## Quick Comparison

| | Delegate | Event |
|---|---|---|
| Who can invoke | Anyone with a reference | Only the declaring class |
| Subscribe / unsubscribe | Direct assignment or `+=` | `+=` / `-=` only |
| Multicast | ✅ | ✅ |
| Use case | Callbacks, LINQ, higher-order functions | Notifications, UI binding |

---

## Related Notes

- [[Delegates_Actions_Funcs|Delegates, Actions & Funcs]]
- [[../Design_Patterns/Observer_Pattern|Observer Pattern — full event-driven design]]
- [[../Memory_Performance/Garbage_Collection|Memory — event subscriptions and GC leaks]]
