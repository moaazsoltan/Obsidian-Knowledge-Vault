---
aliases: 79a1a490-e17f-449a-b72a-67d420760e8c
---
```dataview 
table file.ctime as creation, file.mtime as modification, file.size / 1000 as size_kB, file.path from "Obsidian_Management/Dataview" sort file.mtime desc
```


```dataview
list
WHERE file.folder = "Engineering/Software_Engineering/Tools"
```


```dataview 
list from "Obsidian_Management/Dataview"
```

