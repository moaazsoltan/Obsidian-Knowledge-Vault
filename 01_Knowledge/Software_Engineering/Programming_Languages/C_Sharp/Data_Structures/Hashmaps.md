---
aliases: e0dbf279-3868-4319-9dd9-5a0b4bf98ddb
modified: 2025-12-10 11:23:56
---
# Hashmaps

```CS
public class Solution {
    public int[] TwoSum(int[] nums, int target) {
        var map = new Dictionary<int, int>();

        for (int i = 0; i < nums.Length; i++) 
        {
            if (map.ContainsKey(target - nums[i])) {
                return new int[] {i, map[target - nums[i]]};
            } else {
                map[nums[i]] = i;
            }
        }
        return new int[] {0,0};
    }
}
```


```CS
using System;
using System.Collections.Generic;

class Program
{
    static void Main()
    {
        // Create a dictionary: key = string, value = int
        var ages = new Dictionary<string, int>();

        // Add items
        ages["Alice"] = 30;              // using indexer
        ages.Add("Bob", 25);             // using Add method

        // Read values
        Console.WriteLine(ages["Alice"]);   // 30

        // TryGetValue to avoid exceptions if key is missing
        if (ages.TryGetValue("Charlie", out int charlieAge))
        {
            Console.WriteLine(charlieAge);
        }
        else
        {
            Console.WriteLine("Charlie not found");
        }

        // Check if key exists
        if (ages.ContainsKey("Bob"))
        {
            Console.WriteLine("Bob is in the dictionary");
        }

        // Iterate over key-value pairs
        foreach (var kvp in ages)
        {
            Console.WriteLine($"{kvp.Key} is {kvp.Value} years old");
        }
    }
}

```
