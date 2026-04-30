---
tags:
  - csharp/advanced
  - csharp/patterns
aliases:
  - Dependency Injection
  - DI
  - IoC
  - Inversion of Control
created: 2026-02-09
modified: 2026-04-30 17:38:09
---

# Dependency Injection

[[Advanced_MOC|← Advanced]]

---

## The Principle

> "Don't `new` your dependencies inside a class. Receive them from outside."

```cs
// BAD — hard-coded dependency, impossible to test or swap
public class OrderService
{
    private EmailSender _email = new EmailSender(); // ❌ tightly coupled
}

// GOOD — receive via constructor, depend on the interface
public class OrderService
{
    private readonly IEmailSender _email;

    public OrderService(IEmailSender email) // ✅ injected
    {
        _email = email;
    }
}
```

---

## DI Container (Microsoft.Extensions.DependencyInjection)

```cs
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();

// Register
services.AddTransient<IUserNotifier, EmailUserNotifier>();
services.AddSingleton<IOrderService, OrderService>();

// Build
var provider = services.BuildServiceProvider();

// Resolve — container handles construction + injection
var orderService = provider.GetRequiredService<IOrderService>();
```

---

## Lifetimes

> This is a **lifetime** choice in the DI container — the most important decision when registering a service.

| Lifetime | One instance per... | Use for |
|---|---|---|
| **Transient** | Every request for the type | Lightweight, stateless services |
| **Scoped** | Scope (typically: per web request) | DB contexts, unit-of-work |
| **Singleton** | Application lifetime | Config, caches, thread-safe services |

```cs
services.AddTransient<IOrderService, OrderService>();
services.AddScoped<IDbContext, AppDbContext>();
services.AddSingleton<IConfiguration, MyConfig>();
```

> [!warning] **Captive dependency** — don't inject a Transient or Scoped service into a Singleton. The Singleton lives forever, so it holds the short-lived instance forever, defeating its lifetime.

---

## Constructor Injection (Standard Pattern)

```cs
public class OrderService : IOrderService
{
    private readonly IUserNotifier _notifier;
    private readonly ILogger<OrderService> _logger;

    // Container resolves all parameters automatically
    public OrderService(IUserNotifier notifier, ILogger<OrderService> logger)
    {
        _notifier = notifier;
        _logger   = logger;
    }

    public async Task CreateOrder(int customerId)
    {
        _logger.LogInformation("Creating order for {CustomerId}", customerId);
        await Task.Delay(1);
        _notifier.NotifyUser(customerId);
    }
}
```

---

## Factory Registration (Custom Construction)

Use when you need to wire things the container can't auto-resolve — e.g. event subscriptions:

```cs
services.AddTransient<IOrderService>(sp =>
{
    var os = new OrderService();
    os.OrderCreated += sp.GetRequiredService<IUserNotifier>().NotifyUser;
    return os;
});
```

---

## Registering Multiple Implementations

```cs
services.AddTransient<IOrderCreatedObserver, EmailOrderObserver>();
services.AddTransient<IOrderCreatedObserver, SmsOrderObserver>();

// All implementations injected as IEnumerable<IOrderCreatedObserver>
public class OrderService
{
    public OrderService(IEnumerable<IOrderCreatedObserver> observers)
    {
        _observers = observers;
    }

    public async Task CreateOrder(int id)
    {
        await Task.Delay(1);
        foreach (var o in _observers) o.OnOrderCreated(id);
    }
}
```

---

## DI vs Observer — Choosing Between Them

→ See [[../Design_Patterns/Observer_Pattern#5. Two Implementation Approaches|Observer Pattern — Option A vs Option B]]

---

## DI and Events — Lifetime Pitfall

Events hold **strong references** to subscribers. When combined with DI lifetimes:

- **Singleton publisher + Transient subscriber** → the subscriber is kept alive forever by the event → memory leak
- **Fix:** Use scoped/singleton subscribers for singleton publishers, or unsubscribe in `Dispose()`

```cs
public class MySubscriber : IDisposable
{
    private readonly IPublisher _publisher;

    public MySubscriber(IPublisher publisher)
    {
        _publisher = publisher;
        _publisher.SomethingHappened += OnEvent; // subscribe
    }

    private void OnEvent(object? s, EventArgs e) { }

    public void Dispose()
        => _publisher.SomethingHappened -= OnEvent; // unsubscribe
}
```

---

## Related Notes

- [[../Design_Patterns/Observer_Pattern|Observer Pattern — DI observer list]]
- [[Memory_Performance|Memory & Performance — event memory leaks]]
- [[../Language_Reference/CLR_BCL|CLR & .NET Infrastructure — assemblies]]
