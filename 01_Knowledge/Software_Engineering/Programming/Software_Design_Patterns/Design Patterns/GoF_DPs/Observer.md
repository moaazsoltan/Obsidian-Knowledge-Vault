---
tags:
aliases:
created: 2026-01-02 21:43:45
modified: 2026-02-09 14:20:59
visit-later: true
parent:
uid:
---
> A way to handle notifications, subscriptions or data updates between classes.

Name: Observer, Publish/ Subscriber (PubSub), Dependents
Descrption: Any number of observer obejcts registered for changes to a subject object's state
Goal: Isolate objects that rely on the state of another. promote consistency without coupling

![[Obsidian_Management/attachments/Pasted image 20260208205931.png|750]]

## Another approach
Change manager. Combines singleton  and Mediator pattern. Subjects and subscribers. 

## Code Example: Generic Observer

```cs
using System;
using System.Collections.Generic;
using System.Linq; // Required for .ToArray()
using SMAD.ObserverExample; // Allows top-level code to see the classes below

// ==========================================
// 1. TOP-LEVEL STATEMENTS (Execution Logic)
// ==========================================

Console.WriteLine("--- Starting Monitoring System ---");

TemperatureSensor sensor = new TemperatureSensor();
ConsoleDisplay display = new ConsoleDisplay();
Fan fan = new Fan();

// Register the observers
sensor.AddListener(display);
sensor.AddListener(fan);

// Simulate temperature changes
sensor.SetTemperature(10.0m); // Cast to decimal (m suffix is cleaner than (decimal))
sensor.SetTemperature(15.0m);
sensor.SetTemperature(33.0m); // Fan should turn on here
sensor.SetTemperature(48.3m);
sensor.SetTemperature(60.4m);
sensor.SetTemperature(50.6m);
sensor.SetTemperature(40.7m);
sensor.SetTemperature(29.2m); // Fan should turn off (logic is <= 15 though, so it might stay on depending on your specific logic)

Console.WriteLine("--- Simulation Complete ---");

// ==========================================
// 2. CLASS & INTERFACE DEFINITIONS
// ==========================================

namespace SMAD.ObserverExample
{
    // --- The Interface (Observer) ---
    internal interface ITemperatureListener
    {
        void onPropertyEvent(Object source, string name, decimal temp);
    }

    // --- The Subject (Observable) ---
    internal class TemperatureSensor
    {
        private HashSet<ITemperatureListener> _listeners = new HashSet<ITemperatureListener>();
        private decimal CurrentTemperature { get; set; }

        public void AddListener(ITemperatureListener listener)
        {
            if (listener == null) return;
            _listeners.Add(listener);
        }

        public void RemoveListener(ITemperatureListener listener)
        {
            if (listener == null) return;
            _listeners.Remove(listener);
        }

        public void SetTemperature(decimal newTemp)
        {
            if (CurrentTemperature == newTemp) return;
            CurrentTemperature = newTemp;
            Notify("TemperatureSensor.temperature", newTemp);
        }

        private void Notify(string name, decimal value)
        {
            // .ToArray() creates a copy, allowing modification of the list during iteration if needed
            foreach (var listener in _listeners.ToArray())
            {
                listener.onPropertyEvent(this, name, value);
            }
        }
    }

    // --- Concrete Observer 1: Fan ---
    internal class Fan : ITemperatureListener
    {
        private int _fan_speed;
        private decimal _temperature; // Fixed typo from _temerature

        public void onPropertyEvent(Object source, string name, decimal value)
        {
            if (source is TemperatureSensor && name == "TemperatureSensor.temperature")
            {
                _temperature = value;

                if (this._temperature >= 30)
                {
                    this._fan_speed = 5;
                    Console.WriteLine($"Fan is on. Fan speed: {this._fan_speed}");
                }
                else if (this._temperature <= 15)
                {
                    this._fan_speed = 0;
                    Console.WriteLine($"Fan is off. Fan Speed is: {this._fan_speed}");
                }
                // Note: If temp is between 16 and 29, the fan state remains whatever it was last.
            }
        }
    }

    // --- Concrete Observer 2: Display ---
    internal class ConsoleDisplay : ITemperatureListener
    {
        public void onPropertyEvent(Object source, string name, decimal value)
        {
            if (source is TemperatureSensor && name == "TemperatureSensor.temperature")
            {
                Console.WriteLine($"Current Temperature[{value}]");
            }
        }
    }
}
```

## Code Example: Specific Observer

```cs
using System;
using System.Collections.Generic;
using System.Text;

namespace SMAD.ObserverExample
{
    internal interface ITemperatureListener
    {
        void OnTemperatureChange(decimal temp);
    }
}

```

```cs
using System;
using System.Collections.Generic;
using System.Text;

namespace SMAD.ObserverExample
{
    internal class ConsoleDisplay : ITemperatureListener
    {

        public void OnTemperatureChange(decimal temp)
        {
            Console.WriteLine("Current Temperature[" + temp+"]");
        }
    }
}


namespace SMAD.ObserverExample
{
    internal class Fan : ITemperatureListener

    {
        private int _fan_speed;
        private decimal _temerature;

        public void OnTemperatureChange(decimal newTemp)
        {
            _temerature = newTemp;

            if (this._temerature >= 30) 
            { 
                this._fan_speed = 5; Console.WriteLine("Fan is on. Fan speed: " + this._fan_speed);
            }
            else if (this._temerature <= 15)
            { 
                this._fan_speed = 0;
                Console.WriteLine("Fan is off. Fan Speed is: " + this._fan_speed);
            }
        }
    }
}

```

```cs
using System;
using System.Collections.Generic;
using System.Text;

namespace SMAD.ObserverExample
{
    internal class TemperatureSensor
    {
        private HashSet<ITemperatureListener> _listeners = new HashSet<ITemperatureListener>();
        private decimal CurrentTemperature { get; set; }

        public void AddListener(ITemperatureListener listener)
        {
            if (listener == null) return;
            _listeners.Add(listener);
        }

        public void RemoveListener(ITemperatureListener listener)
        {
            if (listener == null) return;
            _listeners.Remove(listener);
        }

        public void SetTemperature(decimal newTemp)
        {
            if (CurrentTemperature == newTemp) return;
            CurrentTemperature = newTemp;
            Notify(newTemp);
        }

        private void Notify(decimal temp)
        {
            // Safer as iterating over a set then having a value removed mid operation
            // can throw an error
            foreach (var listener in _listeners.ToArray())
                listener.OnTemperatureChange(temp);

        }
    }
}

```


```mermaid
sequenceDiagram
  participant UI as SaleFrame1 (listener)
  participant S as Sale (publisher)

  UI->>S: addPropertyListener(UI)
  Note over S: propertyListeners.add(UI)

  S->>S: setTotal(newTotal)
  Note over S: total = newTotal
  S->>S: publishPropertyEvent("sale.total", total)

  loop for each listener
    S-->>UI: onPropertyEvent(S, "sale.total", total)
  end

  UI->>UI: if name=="sale.total" update textfield

```

## Iproperty Change
> A specialised observer that monitors property changes in other classes.



## Functional Approach (C#)
```cs
namespace HPlusSports.Models
{
    public class TrackedEntity : Entity, INotifyPropertyChanged
    {
        public bool Deleted { get; set; }
        public event PropertyChangedEventHandler PropertyChanged;

        internal T NotifyIfChanged<T>(T fieldValue, T newValue,
            [CallerMemberName] string propertyName = "")
        {
            if (!fieldValue?.Equals(newValue) ?? true)
            {
                PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
            }
            return newValue;
        }
    }
}

```