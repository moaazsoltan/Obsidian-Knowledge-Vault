---
tags:
aliases: 10a4f52f-7893-4d0f-aee9-1da66c5442d3
created: 2025-08-10 14:37:54
modified: 2025-12-13 02:12:31
visit-later: true
parent:
---
# `= this.file.name`
Access modifiers define the visibility of the class.

public, private, 
protected, -> Anything inherited from it
internal just this assembly
file-> just this file
## internal interface
### When you’d use `internal interface`

- You want an interface for **internal architecture** (DI, swapping implementations, testing) but you **don’t want it to be part of your public API**.
    
- You’re building a library and want to expose only the “official” types.