---
aliases: 9453a65e-9be8-45ab-a779-326c78f9a2c0
modified: 2025-12-15 12:43:36
---
# Loops

= this.file.name

## Whlie Loop
```cs

int index = 1;
while(index <=5) {
	Console.WriteLine(index++);
}
```

```cs
int index = 1
do {
Console.WriteLine(index);
} while (index <= 5)
```

## For Each

```cs
var values = Enumerable.Range(1,10).ToArray();

foreach(var value in values) 
{
	Console.WriteLine(value)
}
```