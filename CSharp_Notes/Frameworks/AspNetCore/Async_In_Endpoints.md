---
tags:
  - csharp/aspnetcore
  - csharp/async
aliases:
  - Async Endpoints
  - Async Minimal API
created: 2026-04-30
modified: 2026-04-30 17:38:09
---

# Async in Endpoints

[[AspNetCore_MOC|← ASP.NET Core]]

---

## Why Async in an API?

Every layer of the stack — web server, endpoint handler, DbContext — benefits from async:

![[aspnetcore_async_overview.png]]

When a handler awaits a database call, the thread is freed to handle other requests instead of blocking. This is why all EF Core query methods end in `Async`.

> [!abstract] Without async, a slow DB query blocks a thread for its entire duration. With async, that thread is returned to the pool and reused — the app handles more concurrent requests with the same hardware.

## The Pattern in Endpoints

```cs
group.MapGet("/", async (GameStoreContext dbContext)
    => await dbContext.Games.ToListAsync());
```

- Handler delegate is `async`
- Every I/O call is awaited: `FindAsync`, `ToListAsync`, `SaveChangesAsync`
- Return type is inferred — no need to declare `Task<IResult>`

## All EF Core Async Methods Used in GameStore

| Method | Does |
|---|---|
| `ToListAsync()` | Executes SELECT, returns list |
| `FindAsync(id)` | SELECT by primary key |
| `SaveChangesAsync()` | Commits INSERT/UPDATE/DELETE |
| `ExecuteDeleteAsync()` | Executes DELETE without loading entity |

---

## Related Notes

- [[CRUD_Endpoints|CRUD Endpoints]]
- [[../Entity_Framework/DbContext|DbContext]]
- [[../../Concurrency/Async_Await|Async & Await (C# fundamentals)]]
