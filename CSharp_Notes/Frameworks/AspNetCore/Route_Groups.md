---
tags:
  - csharp/aspnetcore
aliases:
  - Route Groups
  - MapGroup
created: 2026-04-30
modified: 2026-04-30 17:38:09
---

# Route Groups

[[AspNetCore_MOC|← ASP.NET Core]]

---

## What They Are

`MapGroup()` creates a route prefix that all endpoints in the group share. Instead of repeating `/games` on every route, you declare it once.

```cs
var group = app.MapGroup("/games");

group.MapGet("/", ...);        // GET  /games
group.MapGet("/{id}", ...);    // GET  /games/{id}
group.MapPost("/", ...);       // POST /games
group.MapPut("/{id}", ...);    // PUT  /games/{id}
```

Without a group you'd write `app.MapGet("/games", ...)`, `app.MapGet("/games/{id}", ...)` etc. — the prefix is duplicated everywhere.

> [!tip] Groups also let you attach middleware, auth, or filters to a whole set of routes at once — apply `.RequireAuthorization()` to the group rather than each endpoint individually.

## In the GameStore Project

```cs
public static void MapGamesEndpoints(this WebApplication app)
{
    var group = app.MapGroup("/games");

    group.MapGet("/", async (GameStoreContext dbContext) => ...);
    group.MapGet("/{id}", async (int id, GameStoreContext dbContext) => ...);
    group.MapPost("/", async (CreateGameDto newGame, GameStoreContext dbContext) => ...);
    group.MapPut("/{id}", async (int id, UpdateGameDto updatedGame, GameStoreContext dbContext) => ...);

    // Note: this one was accidentally left on app, not group
    app.MapDelete("games/{id}", async (int id, GameStoreContext dbContext) => ...);
}
```

---

## Related Notes

- [[CRUD_Endpoints|CRUD Endpoints]]
- [[Minimal_API_Setup|Minimal API Setup]]
- [[Extension_Methods_WebApp|Extension Methods on WebApp]]
