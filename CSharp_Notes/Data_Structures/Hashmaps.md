---
tags:
  - csharp/data
aliases:
  - Hashmaps
  - Dictionary patterns
  - Two Sum
created: 2025-12-10
modified: 2026-04-30 17:38:09
---

# Dictionaries & Hashmaps

[[Data_Structures_MOC|← Data Structures]]

---

## Core Operations

```cs
var dict = new Dictionary<string, int>();

// Add
dict["Alice"] = 30;        // indexer (add or update)
dict.Add("Bob", 25);       // throws if key already exists
dict.TryAdd("Bob", 99);    // safe — returns false if key exists

// Read
int val = dict["Alice"];                               // throws if missing
bool ok = dict.TryGetValue("Charlie", out int age);   // safe — returns false

// Check
bool exists = dict.ContainsKey("Alice");

// Remove
dict.Remove("Bob");

// Iterate
foreach (var (key, value) in dict)
    Console.WriteLine($"{key}: {value}");

// Default value helper
int count = dict.GetValueOrDefault("missing", 0);
```

---

## Word Frequency Pattern

```cs
Dictionary<string, int> wordCount = new();
foreach (var word in words)
    wordCount[word] = wordCount.GetValueOrDefault(word) + 1;

// Most frequent
var top = wordCount.OrderByDescending(x => x.Value).FirstOrDefault();
Console.WriteLine(top.Key);
```

---

## Two Sum (LeetCode classic)

Uses dictionary for O(n) time complexity instead of O(n²) brute force.

```cs
public int[] TwoSum(int[] nums, int target)
{
    var map = new Dictionary<int, int>(); // value → index

    for (int i = 0; i < nums.Length; i++)
    {
        int complement = target - nums[i];

        if (map.ContainsKey(complement))
            return new int[] { i, map[complement] };

        map[nums[i]] = i; // store current value with its index
    }

    return new int[] { 0, 0 };
}
```

> [!tip] The trick: for each number, check if its **complement** already exists in the map. If yes, we found the pair. If no, record this number so a future element can find it.

---

## Dictionary<K,V> as a Cache / Lookup Table

```cs
// Pre-build a lookup table
var lookup = employees.ToDictionary(e => e.Id, e => e);

// O(1) access by key later
if (lookup.TryGetValue(userId, out var employee))
    Process(employee);
```

---

## Related Notes

- [[Collections|Collections]]
- [[../LINQ_Functional/LINQ|LINQ — ToDictionary, GroupBy]]
- [[../Examples_Snippets/Word_Counter|Word Counter]]
