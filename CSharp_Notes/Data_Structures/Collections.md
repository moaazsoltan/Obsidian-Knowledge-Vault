---
tags:
  - csharp/data
aliases:
  - Collections
  - List
  - Stack
  - Queue
  - HashSet
  - ArrayList
created: 2026-01-20
modified: 2026-04-30 17:38:09
---

# Collections

[[Data_Structures_MOC|← Data Structures]]

---

## Type Overview

> [!warning] Avoid the original non-generic types (`ArrayList`, `Queue`, `Stack` from `System.Collections`). They use `object` internally — no type safety and boxing overhead.

### Modern Generic Types (prefer these)

![[Obsidian_Management/attachments/Pasted image 20260120225238.png|750]]

| Type | Ordered | Duplicates | Key Access | Notes |
|---|---|---|---|---|
| `List<T>` | ✅ | ✅ | By index | General-purpose dynamic array |
| `Stack<T>` | LIFO | ✅ | `Pop/Peek` | Last In First Out |
| `Queue<T>` | FIFO | ✅ | `Dequeue` | First In First Out |
| `Dictionary<K,V>` | ❌ | Keys: ❌ | By key | Hash-based key/value |
| `HashSet<T>` | ❌ | ❌ | — | Unique values, fast lookup |
| `SortedList<K,V>` | ✅ (by key) | Keys: ❌ | By key | — |

### Legacy Types (avoid in new code)

![[Obsidian_Management/attachments/Pasted image 20260120225154.png|750]]

---

## Arrays

```cs
// Declaration
int[]    luckyNumbers = { 4, 8, 15, 16, 23, 42 };
string[] names        = new string[5];
string[] filled       = new string[] { "Alice", "Bob", "Charlie" };

// Multi-dimensional (rectangular)
int[,] grid = new int[2, 3]; // 2 rows × 3 cols
grid[0, 0] = 1;

// Jagged (arrays of arrays)
int[][] jagged = new int[3][];
jagged[0] = new int[] { 1, 2 };
jagged[1] = new int[] { 3, 4, 5 };
```

---

## List<T>

```cs
List<string> names = new List<string> { "Alice", "Bob", "Charlie" };
names.Add("David");
names.Remove("Bob");
names.Reverse();
names.Sort();

// Find
var match  = names.Find(n => n.StartsWith("A")); // first match
bool found = names.Contains("Alice");
int idx    = names.IndexOf("Alice");

// Enumerate
foreach (string name in names)
    Console.WriteLine(name);

// With IEnumerator manually
IEnumerator<string> en = names.GetEnumerator();
while (en.MoveNext())
    Console.WriteLine(en.Current);
```

---

## Stack<T> — LIFO

```cs
var stack = new Stack<string>();
stack.Push("first");
stack.Push("second");  // top

string top  = stack.Peek();  // look without removing
string item = stack.Pop();   // remove and return top
stack.TryPeek(out string? peeked);
```

---

## Queue<T> — FIFO

```cs
var queue = new Queue<int>();
queue.Enqueue(1);
queue.Enqueue(2);

int front = queue.Dequeue();          // remove and return front
bool ok   = queue.TryDequeue(out int val); // safe dequeue
```

### Binary Number Generator (Queue example)

```cs
static int[] GenerateBinaryNumbers(int n)
{
    int[] result = new int[n];
    var q = new Queue<int>();
    q.Enqueue(1);

    for (int i = 0; i < n; i++)
    {
        int current = q.Dequeue();
        result[i] = current;
        q.Enqueue(current * 10);
        q.Enqueue(current * 10 + 1);
    }
    return result; // [1, 10, 11, 100, 101, ...]
}
```

---

## Dictionary<K, V>

```cs
var ages = new Dictionary<string, int>();
ages["Alice"] = 30;        // indexer — add or update
ages.Add("Bob", 25);       // throws if key exists

// Safe access
if (ages.TryGetValue("Charlie", out int age))
    Console.WriteLine(age);

// Existence check
bool exists = ages.ContainsKey("Bob");

// Iterate
foreach (var kvp in ages)
    Console.WriteLine($"{kvp.Key}: {kvp.Value}");
```

### Dictionary vs Hashtable

| | `Dictionary<K,V>` | `Hashtable` |
|---|---|---|
| Generic | ✅ | ❌ |
| Type safe | ✅ | ❌ |
| Invalid key | Throws | Returns null |
| Thread safe | Public static only | ✅ |
| Preserves order | ✅ (insertion order) | ❌ |

---

## HashSet<T>

**Key properties:**
1. **Guaranteed uniqueness** — silently ignores duplicate adds
2. **O(1) lookups** — hash-based, instant regardless of size

```cs
var ids = new HashSet<int>();
ids.Add(1);
ids.Add(2);
ids.Add(1);      // ignored — already exists
Console.WriteLine(ids.Count); // 2

bool has = ids.Contains(1);   // very fast

// Set operations
ids.UnionWith(other);
ids.IntersectWith(other);
ids.ExceptWith(other);
```

---

## Concurrent Collections (thread-safe)

Use when multiple threads access the same collection.

```cs
using System.Collections.Concurrent;

ConcurrentQueue<int>         queue = new();
ConcurrentStack<int>         stack = new();
ConcurrentBag<Person>        bag   = new();
ConcurrentDictionary<K, V>   dict  = new();
```

```cs
// ConcurrentQueue pattern
queue.Enqueue(item);
if (queue.TryDequeue(out var result))
    Process(result);
```

---

## NameValueCollection (multi-value keys)

```cs
var items = new NameValueCollection();
items.Add("l", "larry");
items.Add("l", "leticia"); // same key, two values!

foreach (var key in items.AllKeys)
    Console.WriteLine(items[key]); // "larry,leticia" combined
```

---

## Related Notes

- [[Hashmaps|Dictionaries & Hashmaps — Two Sum example]]
- [[../Concurrency/Producer_Consumer|Producer–Consumer — ConcurrentQueue]]
- [[../Design_Patterns/Iterator_Pattern|Iterator Pattern — IEnumerable internals]]
- [[../LINQ_Functional/LINQ|LINQ — operating on collections]]
