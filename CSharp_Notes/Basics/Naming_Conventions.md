---
tags:
  - csharp/basics
aliases:
  - Naming
  - Conventions
created: 2025-12-22
modified: 2026-04-30 17:38:09
---

# Naming & Typing Conventions

[[Basics_MOC|← Basics]]

---

## Types

| Type | Convention | Example |
|---|---|---|
| Class / Record / Struct / Enum | `PascalCase` | `Sale`, `OrderStatus` |
| Interface | `PascalCase` + `I` prefix | `ISale`, `ITaxAdapter` |
| Namespace | `PascalCase`, dot-separated | `SMAD.Sales`, `Company.Product` |

## Members

| Member | Convention | Example |
|---|---|---|
| Method | `PascalCase` | `GetTax()`, `CalculateTotal()` |
| Property | `PascalCase` | `TotalPrice`, `IsActive` |
| Event | `PascalCase` | `SaleCompleted`, `PropertyChanged` |

## Variables

| Variable | Convention | Example |
|---|---|---|
| Local variable | `camelCase` | `tax`, `totalAmount` |
| Parameter | `camelCase` | `GetTax(Sale sale, decimal rate)` |
| Private field | `_camelCase` | `_taxRate`, `_repository` |
| Public field | `PascalCase` (discouraged) | — |

## Constants & Readonly

```cs
public const          string MaxRetries = "3";          // PascalCase
public static readonly decimal DefaultTaxRate = 0.20m; // PascalCase
```

---

## File Structure

- **One public type per file**
- **File name matches the type name** — `Sale.cs`, `TaxAdapter.cs`

---

## Acronyms

Capitalise only the **first letter** of acronyms:

```cs
HttpClient      // ✅ not HTTPClient
XmlReader       // ✅ not XMLReader
JsonSerializer  // ✅ not JSONSerializer
```

---

## Recommended Practices

- Avoid namespace/type name collisions like `Sale.Sale`
- Prefer **plural namespaces** for collections of entities: `SMAD.Sales` not `SMAD.Sale`
- Keep interfaces near their implementations unless architecture demands separation

---

## Quick Example

```csharp
namespace SMAD.Sales;

public class Sale
{
    private decimal _totalPrice;
    public decimal TotalPrice { get; set; }
}

public interface ITaxAdapter
{
    decimal GetTax(Sale sale);
}
```

---

## Related Notes

- [[../OOP/Encapsulation|Encapsulation & Access Modifiers]]
- [[Keywords|Keywords Reference]]
