---
tags:
aliases:
created: 2025-12-08 21:11:20
modified: 2026-02-17 11:15:16
visit-later: true
parent:
uid:
---
# Composite_Data_Structures

## Collection Data types in C#
```cs
using System.Collection;

var myList = new List<string>();
var myDictionary = new Dictionary<int, int>();
var myQueue = new Queue<string>();

// plus loads more
```
## Arrays
```cs
// Initialisation
int[] luckyNumbers = {4,8,15,16,23,42}
string[] friends = new string[5]; // Array can hold 5 values
string[] names = new string[] { "Alice", "Bob", "Charlie" };
```
### Multi Dimension Arrays
```cs
int[][][][] jagged4D = new int[2][][][];
// Then you'd have to initialize each dimension manually
```

```cs
int[,] my Array = new int[2,3]; // number of rows and columns basically. 2 elements and each has 3 lements
```
## List
```cs
List<string> namesList = new List<string> { "Alice", "Bob", "Charlie" };
namesList.Add("David"); // add modifies original list, append returns a new list.
foreach (string name in namesList)
{
	Console.WriteLine(name);
}
```

