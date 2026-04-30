---
tags:
aliases:
created: 2026-01-02 15:11:26
modified: 2026-02-09 14:21:14
visit-later: true
parent:
uid:
---
> **Intent**: Compose objects into tree structures to represent part-whole hierarchies. Composite lets clients treat individual objects and compositions of objects uniformly.


Definition
**Problem**
- How to treat the composition structure of objects the same way (polymorphically) as a non composite (atomic) object?
**Solution**
- Define classes for composite and atomic objects so that they implement the same interface. Add a list in the composite class that can include individual (atomic) objects

![[Obsidian_Management/attachments/Pasted image 20260102164501.png|500]]
![[Obsidian_Management/attachments/Pasted image 20260103165407.png|750]]

## Example
![[Obsidian_Management/attachments/Pasted image 20260103143118.png]]

![[Obsidian_Management/attachments/Pasted image 20260103143129.png]]
___

```mermaid
sequenceDiagram
actor UI as Controller/UI
participant R as :Register
participant Store as :Store
participant Sale as s:Sale

UI->>R: enterCustomerForDiscount(custID)
R->>Store: c := getCustomer(custID)

alt [c exists]
    rect rgba(200,200,255,0.3)
    Note over R,Sale: ref: "Enter Customer For Discount"\n(c:Customer)
    R->>Sale: enterCustomerForDiscount(c)
    end
    %% (after the referenced interaction finishes, control returns here)
else [c not found]
    R-->>UI: showError("Invalid customer id")
end
```


```mermaid
sequenceDiagram
actor UI as Controller
participant S as s:Sale
participant F as :PricingStrategyFactory
participant PS as ps:CompositeBestForCustomerPricingStrategy
participant ST as st:PercentageDiscountPricingStrategy

UI->>S: enterCustomerForDiscount(c:Customer)
activate S

S->>F: addCustomerPricingStrategy(S)  %% “build/configure pricing for this sale”
activate F

%% Factory queries the Sale for what it needs (Information Expert idea)
F->>S: getCustomer()
S-->>F: c
F->>S: getPricingStrategy()
S-->>F: ps   %% (often the composite already stored in Sale)

%% Factory decides which strategy to add
F->>F: pct := getCustomerPercentage(c)

%% Factory creates atomic strategy and wires it into the composite
F-->>ST: create(pct)
F->>PS: add(ST)

deactivate F
deactivate S

```