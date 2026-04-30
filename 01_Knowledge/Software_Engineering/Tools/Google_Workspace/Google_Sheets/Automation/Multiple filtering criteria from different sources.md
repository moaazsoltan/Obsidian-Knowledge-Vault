---
aliases: 91a66dd1-647c-4725-be5b-7b8cc071bff7
modified: 2026-02-17 11:14:29
---
```
=SORT(UNIQUE(FILTER(FLATTEN(Term_1!N2:N,'S&C'!A2:A,'Salary Mods'!A2:A,Term_2!N2:N),FLATTEN(Term_1!N2:N,'S&C'!A2:A,'Salary Mods'!A2:A,Term_2!N2:N) <> "N/A", FLATTEN(Term_1!N2:N,'S&C'!A2:A,'Salary Mods'!A2:A,Term_2!N2:N) <> "")))
```
