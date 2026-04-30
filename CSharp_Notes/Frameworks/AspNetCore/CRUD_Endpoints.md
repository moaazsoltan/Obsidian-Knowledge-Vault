---
tags:
  - csharp/aspnetcore
aliases:
  - CRUD
  - Minimal API Endpoints
  - MapGet
  - MapPost
  - MapPut
  - MapDelete
created: 2026-04-30
modified: 2026-04-30 17:38:09
---

# CRUD Endpoints

[[AspNetCore_MOC|← ASP.NET Core]]

---

## GET — Retrieve All

```cs
group.MapGet("/", async (GameStoreContext dbContext)
    => await dbContext.Games
        .Include(game => game.Genre)
        .Select(game => new GameSummaryDto(
            game.Id,
            game.Name,
            game.Genre!.Name,
            game.Price,
            game.ReleaseDate
        ))
        .AsNoTracking()
        .ToListAsync());
```

- `Include` eagerly loads the related `Genre` navigation property
- `Select` projects to a DTO — never return raw entities
- `AsNoTracking()` skips change tracking since we're read-only

## GET — Retrieve by ID

```cs
group.MapGet("/{id}", async (int id, GameStoreContext dbContext) =>
{
    var game = await dbContext.Games.FindAsync(id);
    return game is null
        ? Results.NotFound()
        : Results.Ok(new GameDetailsDto(
            game.Id, game.Name, game.GenreId, game.Price, game.ReleaseDate));
})
.WithName(GetGameEndpointName);
```

- `FindAsync` looks up by primary key
- `.WithName()` registers a named route — used by `CreatedAtRoute` in POST

## POST — Create

```cs
group.MapPost("/", async (CreateGameDto newGame, GameStoreContext dbContext) =>
{
    Game game = new()
    {
        Name = newGame.Name,
        GenreId = newGame.GenreId,
        Price = newGame.Price,
        ReleaseDate = newGame.ReleaseDate
    };

    dbContext.Games.Add(game);
    await dbContext.SaveChangesAsync();

    GameDetailsDto gameDto = new(game.Id, game.Name, game.GenreId, game.Price, game.ReleaseDate);
    return Results.CreatedAtRoute(GetGameEndpointName, new { id = gameDto.Id }, gameDto);
});
```

- Maps incoming DTO → entity → saves → maps entity → outgoing DTO
- `CreatedAtRoute` returns `201 Created` with a `Location` header pointing to the new resource

## PUT — Update

```cs
group.MapPut("/{id}", async (int id, UpdateGameDto updatedGame, GameStoreContext dbContext) =>
{
    var existingGame = await dbContext.Games.FindAsync(id);

    if (existingGame is null)
        return Results.NotFound();

    existingGame.Name = updatedGame.Name;
    existingGame.GenreId = updatedGame.GenreId;
    existingGame.Price = updatedGame.Price;
    existingGame.ReleaseDate = updatedGame.ReleaseDate;

    await dbContext.SaveChangesAsync();
    return Results.NoContent();
});
```

- Route parameter comes first (`int id`), request body comes second (`UpdateGameDto`)
- Returns `204 No Content` on success — no body needed

## DELETE

```cs
app.MapDelete("games/{id}", async (int id, GameStoreContext dbContext) =>
{
    await dbContext.Games
        .Where(game => game.Id == id)
        .ExecuteDeleteAsync();

    return Results.NoContent();
});
```

- `ExecuteDeleteAsync()` runs a single `DELETE` SQL statement — no need to load the entity first

## Parameter Binding Summary

| Source | How ASP.NET Core binds it |
|---|---|
| Route `/{id}` | Bound by name match (`int id`) |
| Request body (JSON) | Bound by type (DTO record) |
| DI container | Bound by type (services like `GameStoreContext`) |

---

## Related Notes

- [[Route_Groups|Route Groups]]
- [[DTOs_And_Records|DTOs & Records]]
- [[Data_Annotations_Validation|Data Annotations & Validation]]
- [[Async_In_Endpoints|Async in Endpoints]]
- [[../Entity_Framework/DbContext|DbContext]]
