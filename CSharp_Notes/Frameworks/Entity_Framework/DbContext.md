---
tags:
  - csharp/efcore
aliases:
  - DbContext
  - GameStoreContext
  - Entity Framework Context
created: 2026-04-30
modified: 2026-04-30 17:38:09
---

# DbContext

[[EF_MOC|← Entity Framework Core]]

---

## What it is

`DbContext` is EF Core's gateway to the database. It tracks entities, translates LINQ queries to SQL, and manages connections.

```cs
public class GameStoreContext(DbContextOptions<GameStoreContext> options)
    : DbContext(options)
{
    public DbSet<Game> Games => Set<Game>();
    public DbSet<Genre> Genres => Set<Genre>();
}
```

- Each `DbSet<T>` maps to a table
- The primary constructor syntax passes `options` straight to the base class — no boilerplate

## Registering it

```cs
public static void AddGameStoreDb(this WebApplicationBuilder builder)
{
    var connString = builder.Configuration.GetConnectionString("GameStore");
    builder.Services.AddSqlite<GameStoreContext>(connString,
        optionsAction: options => options.UseSeeding(...));
}
```

`AddSqlite<T>` registers the context and configures the SQLite provider in one call.

## Why DbContext Must Be Scoped

> [!important] DbContext has a **Scoped** lifetime — one instance per HTTP request. This is the correct and required lifetime.

| Reason | Why it matters |
|---|---|
| Opens/closes DB connections per request | Connections are limited and expensive |
| Not thread-safe | Scoped prevents concurrent access across requests |
| Manages transactions | A single scope = a single unit of work |
| Memory | Reusing a context across requests grows its change tracker unboundedly |

`AddSqlite<T>` registers as Scoped automatically — you don't configure this manually.

> [!warning] Never register DbContext as Singleton. It holds a DB connection open for the application lifetime and causes concurrency bugs.

## Accessing DbContext in Endpoints

ASP.NET Core injects it directly from the DI container as a parameter:

```cs
group.MapGet("/", async (GameStoreContext dbContext) =>
    await dbContext.Games.ToListAsync());
```

---

## Related Notes

- [[Migrations|Migrations]]
- [[Data_Seeding|Data Seeding]]
- [[../AspNetCore/Configuration_And_AppSettings|Configuration & AppSettings]]
- [[../../Advanced/Dependency_Injection|Dependency Injection]]
