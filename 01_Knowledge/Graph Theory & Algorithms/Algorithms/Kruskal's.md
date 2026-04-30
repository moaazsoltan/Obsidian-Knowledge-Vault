---
tags:
aliases:
created: 2025-12-28 21:39:37
modified: 2025-12-28 21:43:18
visit-later: true
parent:
uid:
---
https://www.youtube.com/watch?v=71UQH7Pr9kU

## Approach
- Pick the smallest edge then continue to pick smallest edges and not creating any cycles

```mermaid
graph LR
  A ---|4| B
  B ---|2| C
  A ---|8| C
  C ---|5| D
  B ---|6| D
  D ---|3| E
  D ---|7| F
  E ---|1| F
  C ---|9| E
  E ---|10| G
  F ---|11| G
  F ---|12| H
  G ---|13| H

```
