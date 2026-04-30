---
tags:
  - csharp/examples
aliases:
  - Binary Number Generator
created: 2026-02-21
modified: 2026-04-30 17:38:09
---

# Binary Number Generator — Queue

[[Examples_MOC|← Examples & Snippets]]

**Concepts demonstrated:** `Queue<T>`, BFS-style generation, returning arrays.

---

## How It Works

Uses a queue to generate binary numbers in order via **BFS breadth-first expansion**:
- Start with `1`
- Each number dequeued produces two children: `n*10` (append 0) and `n*10+1` (append 1)

```
Dequeue 1     → enqueue 10, 11
Dequeue 10    → enqueue 100, 101
Dequeue 11    → enqueue 110, 111
...
Result: 1, 10, 11, 100, 101, 110, 111...
```

---

```cs
public static int[] GenerateBinaryNumbers(int n)
{
    int[] result = new int[n];
    if (n <= 0) return result;

    var q = new Queue<int>();
    q.Enqueue(1);

    for (int i = 0; i < n; i++)
    {
        int current = q.Dequeue();
        result[i] = current;
        q.Enqueue(current * 10);      // append 0
        q.Enqueue(current * 10 + 1);  // append 1
    }

    return result;
}

// Usage
var binaries = GenerateBinaryNumbers(8);
// [1, 10, 11, 100, 101, 110, 111, 1000]
```

---

## Related Notes

- [[../Data_Structures/Collections|Collections — Queue]]
