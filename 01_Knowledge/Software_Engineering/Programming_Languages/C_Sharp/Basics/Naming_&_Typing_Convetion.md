---
tags:
aliases:
created: 2025-12-13 23:53:13
modified: 2025-12-22 11:27:41
visit-later: true
parent:
uid:
---
# C# Naming & Typing Conventions (Quick Reference)

## Types
- **Classes / Records / Structs / Enums** → `PascalCase`  
  Examples: `Sale`, `TaxMasterAdapter`, `OrderStatus`

- **Interfaces** → `PascalCase` with `I` prefix  
  Examples: `ISale`, `ITaxAdapter`

- **Namespaces** → `PascalCase`, dot-separated  
  Examples: `SMAD.Sales`, `Company.Product.Tax`

---

## Members
- **Methods** → `PascalCase`  
  Examples: `GetTax()`, `CalculateTotal()`, `AddItem()`

- **Properties** → `PascalCase`  
  Examples: `TotalPrice`, `CreatedAt`, `IsActive`

- **Events** → `PascalCase`  
  Example: `SaleCompleted`

---

## Variables
- **Local variables** → `camelCase`  
  Examples: `tax`, `sale`, `totalAmount`

- **Method parameters** → `camelCase`  
  Example: `GetTax(Sale sale, decimal rate)`

- **Fields**
  - **Private fields** → `_camelCase`  
    Examples: `_taxRate`, `_repository`
  - **Public fields** → discouraged  
    If unavoidable: `PascalCase`

---

## Constants & Readonly
- **const** → `PascalCase`  
  Examples: `MaxRetries`, `DefaultTimeoutSeconds`

- **static readonly** → `PascalCase`  
  Example: `DefaultTaxRate`

---

## Files & Structure
- **One public type per file**
- **File name matches type name**  
  Examples: `Sale.cs`, `TaxMasterAdapter.cs`

---

## Acronyms
- Capitalize only the first letter of acronyms:
  - `HttpClient`
  - `XmlReader`
  - `JsonSerializer`

---

## Recommended Practices
- Avoid namespace/type collisions like `Sale.Sale`
- Prefer **plural namespaces** for entities:
  - `SMAD.Sales` instead of `SMAD.Sale`
- Keep interfaces near their implementations unless architecture requires separation

---

## Quick Example

```csharp
namespace SMAD.Sales;

public class Sale
{
    public decimal TotalPrice { get; set; }
}

public interface ITaxAdapter
{
    decimal GetTax(Sale sale);
}

