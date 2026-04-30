---
tags:
  - csharp/tools
aliases:
  - Logging
  - ILogger
  - Log Levels
created: 2026-04-30
modified: 2026-04-30 17:38:09
---

# Logging

[[Tools_MOC|← Tools & Ecosystem]]

---

## Log Levels

.NET logging has six levels, in ascending severity:

| Level | Method | Use for |
|---|---|---|
| Trace | `LogTrace` | Fine-grained diagnostics — disabled in production |
| Debug | `LogDebug` | Development-time detail |
| Information | `LogInformation` | Normal operational events |
| Warning | `LogWarning` | Unexpected but recoverable situations |
| Error | `LogError` | Failures that need attention |
| Critical | `LogCritical` | System failures / unrecoverable errors |

---

## ILogger

`Microsoft.Extensions.Logging.ILogger` is the standard abstraction — inject it rather than using a concrete logger directly.

```cs
using Microsoft.Extensions.Logging;

public class OrderService
{
    private readonly ILogger<OrderService> _logger;

    public OrderService(ILogger<OrderService> logger)
        => _logger = logger;

    public void CreateOrder(int userId)
    {
        _logger.LogInformation("Creating order for user {UserId}", userId);

        try
        {
            // ...
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Failed to create order for user {UserId}", userId);
            throw;
        }
    }
}
```

> [!tip] Use **message templates** with named placeholders (`{UserId}`) rather than string interpolation. This allows structured log sinks (e.g. Serilog, Seq) to index the property value separately.

---

## Setup — Console Logger (minimal)

```cs
using Microsoft.Extensions.Logging;

using ILoggerFactory loggerFactory = LoggerFactory.Create(builder =>
    builder.AddConsole());

ILogger logger = loggerFactory.CreateLogger<Program>();
logger.LogInformation("Application started");
```

---

## Setup — via Dependency Injection (ASP.NET Core / Generic Host)

```cs
var builder = Host.CreateDefaultBuilder()
    .ConfigureServices(services =>
    {
        services.AddTransient<OrderService>();
    });

// ILogger<T> is registered automatically — no manual setup needed
```

Configure minimum level in `appsettings.json`:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft": "Warning"
    }
  }
}
```

---

## Related Notes

- [[Tools_CLI|Tools, CLI & Project Commands]]
- [[../Advanced/Dependency_Injection|Dependency Injection]]
