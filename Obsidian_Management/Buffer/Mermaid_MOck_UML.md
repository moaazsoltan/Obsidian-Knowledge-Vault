---
tags: 
aliases: 09a59b5c-fa7f-41ec-a0fa-7a135a793892
created: 2025-11-18 19:30:04
modified: 2025-11-18 19:30:04
visit-later: true
parent: 
updated: 2025-11-24T21:41
---
# `= this.file.name`

```mermaid
classDiagram

direction LR

  

class User {

+name: String

+creation_date: Date

+getCreationDate()

+login()

}

  

class Account {

+balance: double

+deposit()

}

  

User "1" --> "1..*" Account : owns
```
