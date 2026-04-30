---
tags:
aliases:
created: 2025-12-28 01:01:54
modified: 2025-12-30 10:18:53
visit-later: true
parent:
uid:
---
```mermaid
classDiagram
direction LR

class Member {
  +memberId: String
  +name: String
}

class Book {
  +isbn: String
  +title: String
}

class Copy {
  +copyId: String
  +status: CopyStatus
  +isAvailable(): bool
  +markLoaned(): void
  +markAvailable(): void
}

class Loan {
  +loanId: String
  +loanDate: Date
  +dueDate: Date
  +close(): void
}

class LibrarySystem {
  +borrow(memberId: String, isbn: String): Loan
  +findAvailableCopy(isbn: String): Copy
  +createLoan(memberId: String, copyId: String): Loan
  +returnCopy(copyId: String): void
}

class CopyStatus {
<<enumeration>>
AVAILABLE
LOANED
}

Member "1" --> "0..*" Loan : has loans
Loan "1" --> "1" Copy : is for
Book "1" --> "0..*" Copy : has copies

LibrarySystem ..> Member : identifies member
LibrarySystem ..> Book : looks up book
LibrarySystem ..> Copy : selects available copy
LibrarySystem ..> Loan : creates/records loan

```

___


```mermaid
sequenceDiagram
actor Reader
participant Sys as LibrarySystem
participant Copy
participant Loan

Reader->>Sys: borrow(memberId, isbn)
Sys->>Sys: findAvailableCopy(isbn)
Sys->>Copy: isAvailable()
Sys->>Copy: markLoaned()
Sys->>Loan: <<create>>(memberId, copyId)

```


___







```mermaid
sequenceDiagram
actor Reader
participant LibrarySystem as LibrarySystem
participant Mem as Member
participant Book as Book
participant Loan as Loan
participant Copy as Copy

Reader->>LibrarySystem: Request to borrow
LibrarySystem->>Mem: Identifies Member
LibrarySystem->>Book: findAvailableCopy(sting:isbn)
Loan->>LibrarySystem: isAvailable()  : bool
LibrarySystem->>Loan: CreateLoan(memberId: String, copyId: String)

```

___

```mermaid
sequenceDiagram
actor Reader
participant Sys as LibrarySystem
participant Copy
participant Loan

Reader->>Sys: borrow(memberId, isbn)
Sys->>Copy: findAvailableCopy(isbn)
Copy->>Sys: isAvailable()
Sys->>Copy: marKLoaned()
Sys->>Loan: createLoan(memberid, copyid)



```




___






```mermaid
sequenceDiagram
actor Reader
participant Sys as LibrarySystem
participant Copy
participant Loan

Reader->>Sys: borrow(memberId, isbn)
Sys->>Sys: findAvailableCopy(isbn)

alt copy found
  Sys-->>Sys: Copy
  Sys->>Copy: markLoaned()
  Sys->>Loan: <<create>>(memberId, copyId)
  Sys-->>Reader: confirmation(loanId, dueDate)
else no copy available
  Sys-->>Reader: NotAvailable
end
```
```mermaid
sequenceDiagram
actor Reader
participant Sys as LibrarySystem
participant Copy

Reader->>Sys: borrow(memberId, isbn)
Sys->>Sys: findAvailableCopy(isbn)

alt copy found
  Sys-->>Sys: Copy
  Sys->>Copy: markLoaned()

  create participant L1 as loan1:Loan
  Sys->>L1: <<create>>(memberId, copyId, dueDate)

  Sys-->>Reader: confirmation(loanId, dueDate)
else none found
  Sys-->>Reader: NotAvailable
end

```