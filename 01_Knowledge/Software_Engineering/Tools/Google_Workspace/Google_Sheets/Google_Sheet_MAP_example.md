---
aliases: 4c1e3ded-24bd-4d33-a9fc-9f9c56f533d0
modified: 2026-02-17 11:14:40
---
[referece](https://docs.google.com/spreadsheets/d/1wP_DM2D817XKNXlssNBJn0Oe_ztS7P-wmKSsCmGGiwo/edit#gid=0)
```TypeScript
=MAP( A2:A,AV2:AV,AY2:AY, 
	 lambda(a,b,c, IFERROR(VLOOKUP(a,INDIRECT(b), MATCH($O$1,INDIRECT(c),0),FALSE), 
	 "N/A")))
```

```Go
=MAP(A2:A,B2:B, LAMBDA(a,b,IF(AND(a<>"",b<>""),a & "_" & b,"")) )
```
