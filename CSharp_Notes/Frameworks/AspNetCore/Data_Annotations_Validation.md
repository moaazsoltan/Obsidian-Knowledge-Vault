---
tags:
  - csharp/aspnetcore
aliases:
  - Data Annotations
  - Validation
  - Required
  - Range
  - StringLength
created: 2026-04-30
modified: 2026-04-30 17:38:09
---

# Data Annotations & Validation

[[AspNetCore_MOC|← ASP.NET Core]]

---

## Annotating DTOs

Validation attributes from `System.ComponentModel.DataAnnotations` are placed directly on DTO record parameters:

```cs
public record CreateGameDto(
    [Required][StringLength(50)] string Name,
    [Range(1, 50)] int GenreId,
    [Required][Range(1, 100)] decimal Price,
    DateOnly ReleaseDate
);
```

ASP.NET Core automatically validates the incoming request body against these rules and returns `400 Bad Request` if any fail.

## Common Attributes

| Attribute | What it checks |
|---|---|
| `[Required]` | Value must be present and non-null |
| `[StringLength(max)]` | String length must not exceed `max` |
| `[Range(min, max)]` | Numeric value must be within range |
| `[MinLength(n)]` | Collection or string has at least `n` items/chars |
| `[EmailAddress]` | String matches email format |
| `[RegularExpression(pattern)]` | String matches regex |

## Enabling Validation in Minimal API

In Program.cs, call `AddValidation()` before building the app:

```cs
builder.Services.AddValidation();
```

> [!warning] Without `AddValidation()`, data annotations on DTOs are silently ignored in Minimal API — validation does not run automatically.

---

## Related Notes

- [[DTOs_And_Records|DTOs & Records]]
- [[CRUD_Endpoints|CRUD Endpoints]]
