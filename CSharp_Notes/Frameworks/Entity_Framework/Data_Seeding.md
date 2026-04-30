---
tags:
  - csharp/efcore
aliases:
  - Data Seeding
  - UseSeeding
  - Seed Data
created: 2026-04-30
modified: 2026-04-30 17:38:09
---

# Data Seeding

[[EF_MOC|← Entity Framework Core]]

---

## What it is

Seeding populates the database with initial data (lookup tables, defaults) when it's first created or when it's empty.

## UseSeeding in GameStore

Seeding is wired up inside `AddSqlite` via the `optionsAction` parameter:

```cs
builder.Services.AddSqlite<GameStoreContext>(connString,
    optionsAction: options => options.UseSeeding((context, _) =>
    {
        if (!context.Set<Genre>().Any())
        {
            context.Set<Genre>().AddRange(
                new Genre { Name = "RPG" },
                new Genre { Name = "Platformer" },
                new Genre { Name = "Racing" },
                new Genre { Name = "Sports" }
            );
            context.SaveChanges();
        }
    }));
```

- The `if (!...Any())` guard prevents re-seeding on every startup
- `UseSeeding` runs after migrations are applied

> [!tip] `UseSeeding` is the modern EF Core 9+ approach. Older codebases use `HasData()` inside `OnModelCreating` — that approach ties seed data to migrations and is harder to maintain.

---

## Related Notes

- [[DbContext|DbContext]]
- [[Migrations|Migrations]]
