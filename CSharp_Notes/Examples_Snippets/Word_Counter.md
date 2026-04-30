---
tags:
  - csharp/examples
aliases:
  - Word Counter
created: 2026-02-21
modified: 2026-04-30 17:38:09
---

# Word Counter — String + LINQ + Dictionary

[[Examples_MOC|← Examples & Snippets]]

**Concepts demonstrated:** string normalisation, `HashSet` for exclusion, `Dictionary` for counting, LINQ `OrderByDescending`.

---

```cs
internal class Program
{
    static List<string> NormaliseString(string s)
    {
        // Common words to exclude from counting
        HashSet<string> stopWords = new HashSet<string>
        {
            "the", "a", "or", "an", "it", "and", "but", "is", "are", "of",
            "on", "to", "was", "were", "in", "that", "i", "your", "his",
            "their", "her", "you", "me", "they", "at", "be"
        };

        var str   = s.ToLower().Trim();
        var words = str.Split(' ', '.', '(', ')').ToList();

        // Filter out stop words using LINQ query syntax
        return (from word in words
                where !stopWords.Contains(word)
                select word).ToList();
    }

    public static string FindMostRepeatedWord(string text)
    {
        var words     = NormaliseString(text);
        var wordCount = new Dictionary<string, int>();

        foreach (var word in words)
            wordCount[word] = wordCount.GetValueOrDefault(word) + 1;

        var mostRepeated = wordCount
            .OrderByDescending(x => x.Value)
            .FirstOrDefault();

        return mostRepeated.Key ?? "";
    }

    private static void Main(string[] args)
    {
        string testString = "Lorem Ipsum is simply dummy text of the printing and typesetting " +
            "industry. Lorem Ipsum has been the industry's standard dummy text ever since...";

        Console.Write(FindMostRepeatedWord(testString)); // "lorem"
    }
}
```

---

## Key Patterns Used

| Pattern | Where |
|---|---|
| `HashSet<string>` for O(1) exclusion | Stop words lookup |
| `string.Split` with multiple delimiters | Tokenising |
| `Dictionary.GetValueOrDefault` | Safe increment without `ContainsKey` |
| `OrderByDescending` + `FirstOrDefault` | Finding the top entry |

---

## Related Notes

- [[../Data_Structures/Hashmaps|Dictionaries & Hashmaps]]
- [[../LINQ_Functional/LINQ|LINQ]]
- [[../Basics/Strings|Strings]]
