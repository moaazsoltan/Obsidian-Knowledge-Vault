---
tags:
  - csharp/efcore
aliases:
  - EF Migrations
  - dotnet ef
  - InitialCreate
created: 2026-04-30
modified: 2026-04-30 17:38:09
---

# Migrations

[[EF_MOC|← Entity Framework Core]]

---

## What Migrations Do

A migration is a versioned snapshot of your model changes translated into SQL DDL (CREATE TABLE, ALTER TABLE, etc.). EF Core tracks which migrations have been applied via a `__EFMigrationsHistory` table.

## CLI Commands

```sh
# Generate a new migration from model changes
dotnet ef migrations add InitialCreate --output-dir Data/Migrations

# Apply pending migrations to the database
dotnet ef database update
```

- `InitialCreate` is the migration name — use descriptive names for subsequent ones (`AddPriceColumn`, `RenameUserTable`)
- `--output-dir` puts generated files in `Data/Migrations` rather than the default `Migrations/` root

## Generated Files

Running `migrations add` creates two files:

| File | Purpose |
|---|---|
| `20260424153401_InitialCreate.cs` | `Up()` and `Down()` methods — apply and revert the migration |
| `20260424153401_InitialCreate.Designer.cs` | EF Core snapshot metadata — don't edit manually |

## Applying Migrations at Startup

Instead of running `dotnet ef database update` manually, the GameStore project applies migrations automatically on startup:

```cs
public static void MigrateDb(this WebApplication app)
{
    using var scope = app.Services.CreateScope();
    var dbContext = scope.ServiceProvider.GetRequiredService<GameStoreContext>();
    dbContext.Database.Migrate();
}
```

Called in `Program.cs`:

```cs
app.MigrateDb();
```

> [!tip] Auto-migrating on startup is convenient for development and simple deployments. For production, consider running migrations as a separate deployment step so you control exactly when schema changes apply.

---

## Related Notes

- [[DbContext|DbContext]]
- [[Data_Seeding|Data Seeding]]
- [[../AspNetCore/Minimal_API_Setup|Minimal API Setup]]
