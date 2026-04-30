---
modified: 2025-12-06 20:02:33
---
```Java
for (Transaction t : collection)
{  StdOut.println(t);  }
```
```Java
Iterator<String> i = collection.iterator();
while (i.hasNext())
{
   String s = i.next();
   StdOut.println(s);
}
```