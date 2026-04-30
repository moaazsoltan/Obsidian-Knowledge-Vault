---
tags:
  - csharp/aspnetcore
aliases:
  - DTOs
  - Data Transfer Objects
  - Records as DTOs
created: 2026-04-30
modified: 2026-04-30 17:38:09
---

# DTOs & Records

[[AspNetCore_MOC|← ASP.NET Core]]

---

## What is a DTO?

A **Data Transfer Object** is a simple container used to move data across boundaries — between the client and the API, or between layers. It is never the same object as a domain entity.

> [!important] Never return raw entities from endpoints. If your `Game` entity adds a new internal field, it would leak into every API response. DTOs give you explicit control over the contract.

## Why Records?

`record` is ideal for DTOs — it's immutable, has value equality, and requires less boilerplate than a class with properties.

```cs
// One line — compiler generates constructor, equality, ToString
public record GenreDto(int Id, string Name);

// Equivalent class would be 15+ lines
```

## GameStore DTOs

| DTO | Used for | Includes Genre name? |
|---|---|---|
| `GameSummaryDto` | GET all games (list) | Yes — resolves `Genre.Name` |
| `GameDetailsDto` | GET by id, POST/PUT response | No — exposes `GenreId` only |
| `CreateGameDto` | POST request body | No |
| `UpdateGameDto` | PUT request body | No |
| `GenreDto` | GET all genres | — |

```cs
public record GameSummaryDto(int Id, string Name, string Genre, decimal Price, DateOnly ReleaseDate);

public record GameDetailsDto(int Id, string Name, int GenreId, decimal Price, DateOnly ReleaseDate);

public record CreateGameDto(
    [Required][StringLength(50)] string Name,
    [Range(1, 50)] int GenreId,
    [Required][Range(1, 100)] decimal Price,
    DateOnly ReleaseDate
);
```

## Entity vs DTO — The Flow

```
Client → CreateGameDto → [endpoint] → Game (entity) → dbContext.SaveChanges()
                                                ↓
Client ← GameDetailsDto ← [endpoint] ←─────────┘
```

The entity is the internal representation. The DTO is the public contract.

---

## Related Notes

- [[CRUD_Endpoints|CRUD Endpoints]]
- [[Data_Annotations_Validation|Data Annotations & Validation]]
- [[../../OOP/Structs_Records|Structs & Records]]
