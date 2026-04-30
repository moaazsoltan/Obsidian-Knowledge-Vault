---
tags:
  - C_Sharp
aliases: bdbbfb07-37a8-443f-8935-20c83074f900
created: 2025-08-11 00:15:49
modified: 2025-12-10 11:10:18
visit-later: true
parent:
---
# Abstract_Classes_&_Interfaces

```cs
// abstract means this class is only for inheritance
public bastract class BaseClass
{
	public abstract void MyMethod(); // you force this method to be implemented in any over ridding class
}
```

## Interface
- Unlike a class, an interface can have no instance state and cannot be "new'd" up. 
- A interface essentially contracts a role / capacity. IE if anything claims to be a specific thing it must include these functionalities or roles.
- This makes it excellent for decoupling (swap implementation). -> APIs, third-party code or mock tests
- A class can inherit from various interfaces
- Lastly, interfaces define a stable API surface between components. meaning my app code can stay the same even if underlying classes change.
- Interfaces can also inherit from other interfaces

### Inheritance Example
```cs
public interface IRunner
{
    void Run();
}

public interface ISwimmer
{
    void Swim();
}

public class Triathlete : IRunner, ISwimmer
{
    public void Run()  => Console.WriteLine("Running!");
    public void Swim() => Console.WriteLine("Swimming!");
}

// Usage
IRunner r = new Triathlete();
r.Run();

ISwimmer s = new Triathlete();
s.Swim();
```
### What if interfaces have members with the same name?
```cs
public interface IFoo { void Start(); }
public interface IBar { void Start(); }

public class Gadget : IFoo, IBar
{
    // Explicit implementations:
    void IFoo.Start() => Console.WriteLine("Foo start");
    void IBar.Start() => Console.WriteLine("Bar start");

    // Your own public method (optional):
    public void Start() => Console.WriteLine("Gadget start");
}

// Usage
var g = new Gadget();
((IFoo)g).Start(); // Foo start
((IBar)g).Start(); // Bar start
g.Start();         // Gadget start

```

### Inheriting from other interfaces 
```cs
public interface IVehicle { void Drive(); }
public interface IBoat { void Sail(); }
public interface IAmphibious : IVehicle, IBoat { }

public class Amphicar : IAmphibious
{
    public void Drive() => Console.WriteLine("Driving on road");
    public void Sail()  => Console.WriteLine("Sailing on water");
}

```