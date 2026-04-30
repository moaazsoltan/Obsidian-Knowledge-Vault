---
tags:
aliases:
created: 2025-12-28 01:59:14
modified: 2026-02-17 11:15:43
visit-later: true
parent:
uid:
---
```mermaid
classDiagram
direction LR

class Customer {
  +customerId: String
  +name: String
}

class Table {
  +tableId: String
  +capacity: int
  +status: TableStatus
  +isAvailable(dateTime: DateTime): bool
  +markReserved(): void
}

class Reservation {
  +reservationId: String
  +partySize: int
  +dateTime: DateTime
  +status: ReservationStatus
  +confirm(): void
  +cancel(): void
}

class RestaurantSystem {
  +makeReservation(customerId: String, partySize: int, dateTime: DateTime): Reservation
  +findAvailableTable(partySize: int, dateTime: DateTime): Table
  +cancelReservation(reservationId: String): void
}

class TableStatus {
<<enumeration>>
AVAILABLE
RESERVED
}

class ReservationStatus {
<<enumeration>>
CONFIRMED
CANCELLED
}

Customer "1" --> "0..*" Reservation : makes
Reservation "1" --> "1" Table : reserves
RestaurantSystem ..> Table : selects available table
RestaurantSystem ..> Reservation : creates/records reservation
RestaurantSystem ..> Customer : identifies customer

```

```mermaid
sequenceDiagram
actor Diner
participant Sys as :ResturantSystem
participant Customer as :Customer
participant Res as :Reservation
participant Table as :Table

Diner->>Sys: Request Reservation
Sys->>Sys: findAvailableTable()
Sys->>Table: isAvailable()
Sys->>Table: markReserved()
Sys->> Res: <<create>>confirm()
```



## Canceling reservation
```mermaid
sequenceDiagram
actor Diner
participant Sys as :ResturantSystem
participant Customer as :Customer
participant Res as :Reservation
participant Table as :Table

 
```
___
## Model Answer

```mermaid
sequenceDiagram
actor Diner
participant Sys as RestaurantSystem
participant Table
participant Res as Reservation

Diner->>Sys: makeReservation(customerId, partySize, dateTime)
Sys->>Sys: findAvailableTable(partySize, dateTime)

alt table found
  Sys-->>Sys: Table
  Sys->>Table: isAvailable(dateTime)
  Sys->>Table: markReserved()
  Sys->>Res: <<create>>(customerId, tableId, partySize, dateTime)
  Sys->>Res: confirm()
  Sys-->>Diner: confirmation(reservationId)
else no table available
  Sys-->>Diner: NoTableAvailable
end
```
