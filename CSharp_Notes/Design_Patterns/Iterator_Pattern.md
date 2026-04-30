---
tags:
  - csharp/patterns
aliases:
  - Iterator Pattern
  - IEnumerable
  - IEnumerator
created: 2026-02-07
modified: 2026-04-30 17:38:09
---

# Iterator Pattern

[[Design_Patterns_MOC|← Design Patterns]]

---

## Intent

Provide a way to access elements of a collection **sequentially** without exposing its underlying representation.

In C#, this is built into the language via `IEnumerable<T>` and `IEnumerator<T>` — it's what makes `foreach` work on anything.

![[Obsidian_Management/attachments/Pasted image 20260207225416.png]]

---

## How foreach Works

`foreach` calls `GetEnumerator()` under the hood:

```cs
foreach (var seat in cinema)
{
    Console.WriteLine(seat);
}

// Is equivalent to:
var enumerator = cinema.GetEnumerator();
while (enumerator.MoveNext())
{
    var seat = enumerator.Current;
    Console.WriteLine(seat);
}
```

---

## Implementing IEnumerable<T> + IEnumerator<T>

### Cinema Hall Example (rows A–D, seats 1–4)

```cs
class CinemaEnumerator : IEnumerator<string>
{
    char? row  = null;
    int?  seat = null;

    public string Current => $"{row}{seat}";
    object IEnumerator.Current => Current;
    public void Dispose() { }

    public bool MoveNext()
    {
        if (seat == null || row == null)
        {
            seat = 1; row = 'A'; return true;
        }

        if (row == 'D' && seat == 4) return false;

        seat = (seat++ % 4) + 1;
        if (seat == 1)
        {
            row = row switch { 'A' => 'B', 'B' => 'C', 'C' => 'D', _ => row };
        }
        return true;
    }

    public void Reset() { row = null; seat = null; }
}

class CinemaHall : IEnumerable<string>
{
    public IEnumerator<string> GetEnumerator() => new CinemaEnumerator();
    IEnumerator IEnumerable.GetEnumerator()    => GetEnumerator();
}

// Usage
var cinema = new CinemaHall();
foreach (var seat in cinema)
    Console.WriteLine($"Seat: {seat}"); // A1, A2, A3, A4, B1...
```

---

### Library Example (shelves with variable book counts)

```cs
class LibraryEnumerator : IEnumerator<string>
{
    private int[] _data;
    private int ShelfIndex = 0;
    private int BookIndex  = 0;
    private bool _started  = false;

    public LibraryEnumerator(int[] data) { _data = data; Reset(); }

    public string Current => $"Shelf {ShelfIndex} Book {BookIndex}";
    object IEnumerator.Current => Current;
    public void Dispose() { }

    public bool MoveNext()
    {
        if (!_started) { _started = true; BookIndex = -1; }

        BookIndex++;

        // Fast-forward: skip empty shelves
        while (ShelfIndex < _data.Length && BookIndex >= _data[ShelfIndex])
        {
            ShelfIndex++;
            BookIndex = 0;
        }

        return ShelfIndex < _data.Length;
    }

    public void Reset() { ShelfIndex = 0; BookIndex = 0; _started = false; }
}

class Library : IEnumerable<string>
{
    private int[] _booksPerShelf;
    public Library(int[] counts) { _booksPerShelf = counts; }

    public IEnumerator<string> GetEnumerator() => new LibraryEnumerator(_booksPerShelf);
    IEnumerator IEnumerable.GetEnumerator()    => GetEnumerator();
}

// Usage
var library = new Library(new[] { 3, 2, 5 });
foreach (var book in library)
    Console.WriteLine(book);
```

---

## Infinite Sequence Example (yield)

For simple iterators, `yield return` is far cleaner than implementing `IEnumerator<T>` manually:

```cs
static IEnumerable<(string Date, int Days)> MonthsAndDays(int fromYear, int toYear)
{
    for (int year = fromYear; year < toYear; year++)
    for (int month = 1; month <= 12; month++)
        yield return ($"{year:D4}-{month:D2}", DateTime.DaysInMonth(year, month));
}

foreach (var (date, days) in MonthsAndDays(2020, 2024))
    Console.WriteLine($"{date}: {days} days");
```

---

## IEnumerator<T> Contract

| Member | Description |
|---|---|
| `Current` | The current element |
| `MoveNext()` | Advance; return `false` when exhausted |
| `Reset()` | Return collection to beginning |
| `Dispose()` | Clean up resources / event subscriptions |

---

## Related Notes

- [[Builder_Pattern|Builder Pattern]]
- [[../Data_Structures/Collections|Collections]]
- [[../LINQ_Functional/LINQ|LINQ — deferred execution uses IEnumerable]]
