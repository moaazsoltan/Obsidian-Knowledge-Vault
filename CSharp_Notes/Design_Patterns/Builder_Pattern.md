---
tags:
  - csharp/patterns
aliases:
  - Builder Pattern
  - Fluent Builder
  - Step Builder
created: 2026-02-09
modified: 2026-04-30 17:38:09
---

# Builder Pattern

[[Design_Patterns_MOC|← Design Patterns]]

---

## Intent

> An object takes responsibility for constructing another object, isolating construction from the object itself.

- **Factory** — builds multiples of the same type
- **Builder** — a craftsman's set of steps; each step can be customised

**Goals:**
- Encapsulates how the product is represented
- Allows step-by-step control of construction
- Re-use of the construction process
- Avoids constructors with many parameters

![[Obsidian_Management/attachments/Pasted image 20260211162741.png|750]]

---

## Fluent Builder (method chaining)

Each configuration method returns `this`, enabling readable chain calls.

```cs
public sealed class Pizza
{
    public string Size { get; }
    public bool ExtraCheese { get; }
    public IReadOnlyList<string> Toppings { get; }

    private Pizza(string size, bool extraCheese, List<string> toppings)
        => (Size, ExtraCheese, Toppings) = (size, extraCheese, toppings);

    public sealed class Builder
    {
        private string _size = "Medium";
        private bool _extraCheese;
        private readonly List<string> _toppings = new();

        public Builder Size(string size)           { _size = size;           return this; }
        public Builder ExtraCheese()               { _extraCheese = true;    return this; }
        public Builder AddTopping(string topping)  { _toppings.Add(topping); return this; }

        public Pizza Build()
            => new Pizza(_size, _extraCheese, new List<string>(_toppings));
    }
}

// Usage — reads like a configuration script
var pizza = new Pizza.Builder()
    .Size("Large")
    .ExtraCheese()
    .AddTopping("Mushrooms")
    .AddTopping("Olives")
    .Build();
```

---

## Step Builder (compile-time enforcement)

Interfaces ensure required fields are provided in order — you literally **can't call `Build()` until all required steps are done**.

```cs
public class User
{
    public string Email { get; }
    public string Name  { get; }

    private User(string email, string name) => (Email, Name) = (email, name);

    // Step interfaces — each unlocks the next
    public interface IEmailStep { INameStep WithEmail(string email); }
    public interface INameStep  { IBuildStep WithName(string name); }
    public interface IBuildStep { User Build(); }

    public sealed class Builder : IEmailStep, INameStep, IBuildStep
    {
        private string _email = "";
        private string _name  = "";

        public INameStep  WithEmail(string email) { _email = email; return this; }
        public IBuildStep WithName(string name)   { _name  = name;  return this; }
        public User       Build()                 => new User(_email, _name);
    }
}

// Usage — compiler enforces the order
User user = new User.Builder()
    .WithEmail("ada@example.com")
    .WithName("Ada Lovelace")
    .Build();
```

---

## Fluent Naming Conventions

| Prefix | Use |
|---|---|
| `With` | Set a required property |
| `Add` | Append to a collection |
| `Enable` / `Use` | Toggle a feature on |
| `From` | Source/origin of data |

---

## .NET Examples of Fluent Builders

```cs
// IHostBuilder
Host.CreateDefaultBuilder()
    .ConfigureAppConfiguration(config => config.AddJsonFile("appsettings.json"))
    .ConfigureServices(services => services.AddSingleton<IMyService, MyService>())
    .Build();

// StringBuilder (conceptually a builder)
new StringBuilder()
    .Append("Hello ")
    .Append("World")
    .ToString();
```

---

## Related Notes

- [[Observer_Pattern|Observer Pattern]]
- [[../OOP/Classes_Objects|Classes & Objects — Constructors]]
- [[../Language_Reference/CLR_BCL|DI & .NET Infrastructure]]
