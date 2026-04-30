---
tags:
aliases: dfe2c451-4931-45dd-8ef6-0451be858857
created: 2025-08-10 02:46:43
modified: 2025-12-15 12:41:40
visit-later: true
parent:
---
# `= this.file.name`

Quick and easy way to represent the shape of data. They are immutable
```cs
record MyRecord(string fieldA, string fieldB)

//records can be deconstructed out of the box
var instance = new MyRecord("one", "two");
var(one, two) = instance;
record MyRecord(string one, string two);

```
