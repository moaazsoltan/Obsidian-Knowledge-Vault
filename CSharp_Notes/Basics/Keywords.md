---
tags:
  - csharp/basics
aliases:
  - Keywords
created: 2025-12-10
modified: 2026-04-30 17:38:09
---

# C# Keywords Reference

[[Basics_MOC|← Basics]]

---

## Reserved Keywords

| | | | | |
|---|---|---|---|---|
| abstract | as | base | bool | break |
| byte | case | catch | char | checked |
| class | const | continue | decimal | default |
| delegate | do | double | else | enum |
| event | explicit | extern | false | finally |
| fixed | float | for | foreach | goto |
| if | implicit | in | int | interface |
| internal | is | lock | long | namespace |
| new | null | object | operator | out |
| override | params | private | protected | public |
| readonly | ref | return | sbyte | sealed |
| short | sizeof | stackalloc | static | string |
| struct | switch | this | throw | true |
| try | typeof | uint | ulong | unchecked |
| unsafe | ushort | using | virtual | void |
| volatile | while | | | |

---

## Contextual Keywords

These only have special meaning in specific contexts.

| | | | | |
|---|---|---|---|---|
| add | alias | allows | and | args |
| ascending | async | await | by | descending |
| dynamic | equals | from | get | global |
| group | init | into | join | let |
| managed | nameof | nint | not | notnull |
| nuint | on | or | orderby | partial |
| record | remove | required | select | set |
| unmanaged | value | var | when | where |
| with | yield | | | |

---

## Key Ones to Know

| Keyword | Purpose |
|---|---|
| `abstract` | Must be overridden in derived class |
| `virtual` | Can be overridden in derived class |
| `override` | Overrides a virtual/abstract member |
| `new` | Hides (not overrides) a base member |
| `sealed` | Prevents further inheritance / overriding |
| `ref` / `out` / `in` | Pass by reference |
| `async` / `await` | Asynchronous programming |
| `nameof` | Returns string name of member at compile time |
| `is` / `as` | Type testing / safe casting |
| `record` | Immutable data type (C# 9+) |
| `init` | Property settable only during object initialisation |
| `with` | Non-destructive mutation of records |
| `yield` | Iterator pattern — lazy sequence generation |

---

## Related Notes

- [[Control_Flow|Control Flow]]
- [[../OOP/Encapsulation|Access Modifiers]]
