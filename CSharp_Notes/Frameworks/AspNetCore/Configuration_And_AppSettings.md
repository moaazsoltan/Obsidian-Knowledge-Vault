---
tags:
  - csharp/aspnetcore
aliases:
  - Configuration
  - AppSettings
  - IConfiguration
  - Connection Strings
created: 2026-04-30
modified: 2026-04-30 17:38:09
---

# Configuration & AppSettings

[[AspNetCore_MOC|← ASP.NET Core]]

---

## The Configuration System

ASP.NET Core merges configuration from multiple sources into a single `IConfiguration` interface:

![[aspnetcore_configuration_system.png]]

| Source | Use for |
|---|---|
| `appsettings.json` | Non-sensitive defaults |
| `appsettings.Development.json` | Dev overrides (not committed) |
| Environment variables | Prod/staging values |
| User Secrets | Sensitive local values (dev only) |
| Command line args | One-off overrides |

Sources are applied in order — later sources override earlier ones.

## Connection Strings in appsettings.json

```json
{
  "ConnectionStrings": {
    "GameStore": "Data Source=GameStore.db"
  }
}
```

Reading it in code:

```cs
var connString = builder.Configuration.GetConnectionString("GameStore");
```

> [!warning] Never store credentials (passwords, API keys) in `appsettings.json` — it's committed to source control. Use User Secrets locally and environment variables in production.

![[aspnetcore_configuration_secrets.png]]

## Environment-Specific Files

`appsettings.Development.json` is only loaded when `ASPNETCORE_ENVIRONMENT=Development`. It can override any value from the base `appsettings.json`.

```json
// appsettings.Development.json
{
  "ConnectionStrings": {
    "GameStore": "Data Source=GameStore.db"
  }
}
```

---

## Related Notes

- [[../Entity_Framework/DbContext|DbContext]]
- [[Minimal_API_Setup|Minimal API Setup]]
