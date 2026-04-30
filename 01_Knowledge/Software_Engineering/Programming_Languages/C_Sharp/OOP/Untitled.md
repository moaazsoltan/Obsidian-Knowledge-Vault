---
tags:
aliases:
created: 2025-12-16 22:51:35
modified: 2025-12-22 11:27:40
visit-later: true
parent:
uid:
---
# New Note
```csharp
// C# Interface Method Implementation: Implicit vs Explicit

// Implicit implementation
public class PercentDiscountPricingStrategy : ISalePricingStrategy
{
    public decimal GetTotal(Sale sale) => 0m;
}

// - Accessible via class and interface
var s1 = new PercentDiscountPricingStrategy();
s1.GetTotal(sale); // ✅

ISalePricingStrategy i1 = s1;
i1.GetTotal(sale); // ✅


// Explicit implementation
public class PercentDiscountPricingStrategy2 : ISalePricingStrategy
{
    decimal ISalePricingStrategy.GetTotal(Sale sale) => 0m;
}

// - Accessible only via the interface (not via the class type)
var s2 = new PercentDiscountPricingStrategy2();
// s2.GetTotal(sale); // ❌ won't compile

ISalePricingStrategy i2 = s2;
i2.GetTotal(sale); // ✅


// Note: `override` is for base class virtual/abstract members, not interfaces.
