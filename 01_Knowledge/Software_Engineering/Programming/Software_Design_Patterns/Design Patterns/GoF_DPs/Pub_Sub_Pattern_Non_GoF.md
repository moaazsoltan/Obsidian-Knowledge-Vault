---
tags:
aliases:
created: 2026-01-03 19:20:14
modified: 2026-02-09 14:21:14
visit-later: true
parent:
uid:
---
> GSame logic as an observer but more decoupled. Pub/sub pattern can be considered more efficient.

## Quick preference guide
- **Single app / UI / model updates / simple domain notifications** → **Observer**
- **Many modules / plugins / microservices / multiple producers & consumers** → **Pub/Sub** (but add tracing + discipline)
___
The Publish-Subscribe (Pub/Sub) design pattern differs from the Observer pattern and is not one of the GoF
patterns.
- In the pub/sub pattern, publishers do not send messages directly to subscribers; instead, messages are sent
via brokers.
- Publishers categorize messages into classes (topics).
- The Publisher sends messages (events) to related channels in the broker.
- Subscribers sign up for the topics they are interested in.
- The Publisher sends the message (event) to the message broker, and the message broker broadcasts the
message to the right subscriber(s).
- Publishers do not know who the subscribers are or which (if any) topics they subscribe to. And Vice Versa.

![[Obsidian_Management/attachments/Pasted image 20260103192043.png]]


```cs
using System;
using System.Collections.Generic;

public class EventBus
{
    private readonly Dictionary<string, List<Action<object>>> _handlers = new();

    public void Subscribe(string topic, Action<object> handler)
    {
        if (!_handlers.ContainsKey(topic))
            _handlers[topic] = new List<Action<object>>();

        _handlers[topic].Add(handler);
    }

    public void Publish(string topic, object message)
    {
        if (!_handlers.TryGetValue(topic, out var list)) return;

        foreach (var h in list)
            h(message);
    }
}

public record TemperatureChanged(string SensorId, decimal NewTemp);

public class TemperatureSensor
{
    private readonly EventBus _bus;
    public string Id { get; }

    public TemperatureSensor(string id, EventBus bus)
    {
        Id = id;
        _bus = bus;
    }

    public void SetTemperature(decimal newTemp)
    {
        // Sensor publishes to a TOPIC, doesn’t know who listens
        _bus.Publish("temperature.changed", new TemperatureChanged(Id, newTemp));
    }
}

public class TemperatureDisplay
{
    public TemperatureDisplay(EventBus bus)
    {
        // Display subscribes to a TOPIC, doesn’t know publishers
        bus.Subscribe("temperature.changed", msg =>
        {
            var e = (TemperatureChanged)msg;
            Console.WriteLine($"[Pub/Sub Display] {e.SensorId}: {e.NewTemp} °C");
        });
    }
}

public static class Program
{
    public static void Main()
    {
        var bus = new EventBus();
        var display = new TemperatureDisplay(bus);

        var kitchen = new TemperatureSensor("Kitchen", bus);
        var outside = new TemperatureSensor("Outside", bus);

        kitchen.SetTemperature(21.5m);   // display updates
        outside.SetTemperature(9.0m);    // same display updates (different publisher)
    }
}
```