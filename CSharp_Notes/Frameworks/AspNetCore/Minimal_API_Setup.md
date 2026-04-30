---
tags:
  - csharp/aspnetcore
aliases:
  - Minimal API
  - Program.cs
  - WebApplication
created: 2026-04-30
modified: 2026-04-30 17:38:09
---

# Minimal API Setup

[[AspNetCore_MOC|← ASP.NET Core]]

---

## Project Structure

A Minimal API project has no controllers — endpoints are registered directly in `Program.cs` or via extension methods.

```
GameStore.Api/
  Models/          ← domain entities
  Dtos/            ← data transfer objects
  Endpoints/       ← endpoint extension methods
  Data/            ← DbContext + migrations
  Program.cs       ← entry point
  appsettings.json
```

## Program.cs — The Builder/App Pattern

Everything flows through two objects: `builder` (configure services) and `app` (configure the pipeline).

```cs
var builder = WebApplication.CreateBuilder(args);

// Register services
builder.Services.AddValidation();
builder.AddGameStoreDb();         // custom extension method

var app = builder.Build();

// Register endpoints
app.MapGamesEndpoints();          // custom extension method
app.MapGenresEndpoints();

// Apply EF Core migrations on startup
app.MigrateDb();

app.Run();
```

> [!abstract] `builder.Services` is the DI container. Anything registered here can be injected into endpoints and services. `app` is the HTTP pipeline — `Map*` calls wire up route handlers.

## The Two Phases

| Phase | Object | What you do |
|---|---|---|
| Before `builder.Build()` | `builder` | Register services, configure options |
| After `builder.Build()` | `app` | Add middleware, map routes, run |

## Project File

The project targets `net10.0` with nullable enabled and uses EF Core + SQLite:

```xml
<PackageReference Include="Microsoft.EntityFrameworkCore.Sqlite" Version="10.0.7" />
<PackageReference Include="Microsoft.EntityFrameworkCore.Design" Version="10.0.7" />
```

---

## Related Notes

- [[Route_Groups|Route Groups]]
- [[CRUD_Endpoints|CRUD Endpoints]]
- [[Extension_Methods_WebApp|Extension Methods on WebApp]]
- [[../Entity_Framework/DbContext|DbContext]]
