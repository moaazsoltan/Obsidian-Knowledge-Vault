---
tags:
  - csharp/aspnetcore
aliases:
  - Extension Methods WebApp
  - MapGamesEndpoints
  - AddGameStoreDb
created: 2026-04-30
modified: 2026-04-30 17:38:09
---

# Extension Methods on WebApp

[[AspNetCore_MOC|← ASP.NET Core]]

---

## Why

`Program.cs` grows quickly. Extension methods let you move endpoint registration and service setup into their own files while keeping `Program.cs` clean.

## Pattern

A `static` class with a `static` method whose first parameter is `this WebApplication` (or `this WebApplicationBuilder`):

```cs
public static class GameEndpoints
{
    public static void MapGamesEndpoints(this WebApplication app)
    {
        var group = app.MapGroup("/games");
        group.MapGet("/", ...);
        // ...
    }
}
```

Then in `Program.cs`:

```cs
app.MapGamesEndpoints();   // reads like natural language
app.MapGenresEndpoints();
app.MigrateDb();
```

## Two Extension Targets

| Target | Used for |
|---|---|
| `this WebApplication app` | Registering routes, middleware, running migrations |
| `this WebApplicationBuilder builder` | Registering services (DI) |

```cs
// Service registration
public static void AddGameStoreDb(this WebApplicationBuilder builder)
{
    builder.Services.AddSqlite<GameStoreContext>(...);
}

// Called in Program.cs before builder.Build()
builder.AddGameStoreDb();
```

> [!tip] This is the same pattern as the built-in `builder.Services.AddValidation()` and `app.UseRouting()` — the framework itself is built on extension methods.

---

## Related Notes

- [[Minimal_API_Setup|Minimal API Setup]]
- [[Route_Groups|Route Groups]]
- [[../Entity_Framework/DbContext|DbContext]]
- [[../../Functions_Delegates/Extension_Methods|Extension Methods (C# fundamentals)]]
