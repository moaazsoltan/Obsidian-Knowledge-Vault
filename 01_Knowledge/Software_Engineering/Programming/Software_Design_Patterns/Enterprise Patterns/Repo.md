---
tags:
aliases:
created: 2026-02-12 15:22:47
modified: 2026-02-23 20:19:43
visit-later: true
parent:
uid:
---
# Repository Pattern (Enterprise / DDD)

## Mental model
A **Repository** is a **data-access gateway** for a specific aggregate/entity (e.g., `Salesperson`).  
You ask it domain-friendly questions like `GetWithOrders()` instead of writing queries everywhere.

## Purpose
- **Hide persistence details** (EF Core / SQL / API / files) behind an interface
- **Keep business logic clean** (works with domain terms, not DB terms)
- **Centralize queries** for that entity/aggregate
- **Improve testability** by mocking the repository

## Not GoF
Repository is **not a GoF pattern** (it’s an **enterprise/architectural** pattern, common in DDD).

## Closest GoF “vibe”
- **Facade** (most common): simplified interface over complex persistence subsystem
- Sometimes resembles **Adapter** (wrapping a specific data source API)
- Sometimes resembles **Proxy** (caching, lazy loading, access control)

## Example interface
```csharp
public interface ISalesPersonRepository
{
    Task<List<Salesperson>> GetSalesPeopleByStateGroup(string state);
    Task<List<Salesperson>> GetWithOrders();
}
