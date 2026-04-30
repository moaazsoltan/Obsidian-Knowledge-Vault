---
tags:
  - csharp/basics
aliases:
  - String Operations
  - String Formatting
created: 2026-01-26
modified: 2026-04-30 17:38:09
---

# Strings

[[Basics_MOC|← Basics]]

---

## Core Operations

```cs
string str1 = "The quick brown fox jumps over the lazy dog.";

// Length & character access
int len    = str1.Length;
char ch    = str1[14];

// Search
int idx    = str1.IndexOf('e');
int idx2   = str1.IndexOf("fox");
int last   = str1.LastIndexOf("the");

// Replace
string replaced = str1.Replace("fox", "cat");

// Compare (ordinal: < 0, 0, > 0)
int cmp = String.Compare(str1, str2);
bool eq = str1.Equals(str2);

// Join / Concat
string joined = String.Join('.', new[] { "one", "two", "three" });
string concat = String.Concat(strs);
```

---

## Formatting

> General format: `{index[,alignment]:[format]}`

| Code | Meaning |
|---|---|
| `D` | Decimal integer |
| `N` | Number (thousands separator) |
| `F` | Fixed-point |
| `E` | Exponential |
| `C` | Currency (locale) |
| `P` | Percent |
| `X` | Hexadecimal |
| `G` | General |

```cs
int val1    = 1234;
decimal val2 = 1234.5678m;

Console.WriteLine($"{val1:D}, {val1:N}, {val1:F}, {val1:G}");
Console.WriteLine($"{val2:E}, {val2:N4}, {val2:C2}");

// Alignment: positive = right-align, negative = left-align
Console.WriteLine($"{"Float Val",-15} {"Int Val",10}");
Console.WriteLine($"{f1,-15} {i1,10}");
```

---

## String Interpolation

```cs
string make  = "Mercedes-Benz";
int    year  = 2020;
float  miles = 8_450.27f;
decimal price = 60_275.0m;

// Basic interpolation
Console.WriteLine($"This car is a {year} {make}");

// Inline expressions
Console.WriteLine($"{miles * 1.6:F2} km, costs {price:C2}");

// Escape braces with {{ }}
Console.WriteLine($"{year} {make} {{{model}}}");
```

---

## StringBuilder

> [!tip] Use `StringBuilder` when concatenating in a loop — avoids repeated heap allocations.

```cs
StringBuilder sb = new StringBuilder("Initial. ", 200);

sb.Append("The quick brown fox ");
sb.AppendLine();
sb.AppendFormat("He did this {0} times.", 10);
sb.AppendJoin(",", new[] { "goats", "cats", "pigs" });
sb.Replace("fox", "cat");
sb.Insert(0, "Prefix: ");

Console.WriteLine(sb.ToString()); // convert once
```

---

## Parsing

```cs
// Parse — throws FormatException on failure
int n = int.Parse("1234");
int n2 = int.Parse("1,234", NumberStyles.AllowThousands);

// TryParse — safe, returns bool
bool ok = Int32.TryParse("1234", out int result);
```

---

## Char Filtering Helpers

```cs
char.IsPunctuation(c);
char.IsWhiteSpace(c);
char.IsLetterOrDigit(c);
char.IsUpper(c);
char.IsLower(c);
char.IsDigit(c);
```

---

## Validation Examples

```cs
static bool IsUpperCase(this string s) => s.All(char.IsUpper);

static bool IsPasswordComplex(string s) =>
    s.Any(char.IsUpper) &&
    s.Any(char.IsLower) &&
    s.Any(char.IsDigit);
```

---

## Regex

### Basic Match

```cs
using System.Text.RegularExpressions;

Regex CapWords = new Regex(@"[A-Z]\w+");             // literal string, @ prefix
Regex NoCase   = new Regex(@"fox", RegexOptions.IgnoreCase);

bool isMatch = CapWords.IsMatch(str1);

// First match
Match m = CapWords.Match(str1);
while (m.Success) {
    Console.WriteLine(m.Value);
    m = m.NextMatch();
}

// All matches
MatchCollection mc = CapWords.Matches(str1);
```

### Capturing Groups

```cs
Regex dateRx = new Regex(@"(\d+)/(\d+)/(\d+)");
Match m = dateRx.Match("04/26/2026");
string mm = m.Groups[1].Value;
string dd = m.Groups[2].Value;
string yy = m.Groups[3].Value;
```

### Named Groups + Replace

```cs
return Regex.Replace(sourceDate,
    @"^(?<mon>\d{1,2})/(?<day>\d{1,2})/(?<year>\d{2,4})$",
    "${year}-${mon}-${day}");
```

### Replace with MatchEvaluator

```cs
string MakeUpper(Match m) {
    string s = m.ToString();
    return m.Index == 0 ? s : s.ToUpper();
}
string result = CapWords.Replace(str1, new MatchEvaluator(MakeUpper));
```

### Timeouts (guard against catastrophic backtracking)

```cs
Regex rx = new Regex(@"(a+a+)+b", RegexOptions.None, TimeSpan.FromMilliseconds(1000));
try {
    MatchCollection mc = rx.Matches(thestr);
}
catch (RegexMatchTimeoutException e) {
    Console.WriteLine($"Regex timed out: {e.MatchTimeout}");
}
```

---

## Related Notes

- [[Variables_Types|Variables & Types]]
- [[Functions|Functions & Parameters]]
- [[../Examples_Snippets/Word_Counter|Word Counter — String + LINQ Example]]
