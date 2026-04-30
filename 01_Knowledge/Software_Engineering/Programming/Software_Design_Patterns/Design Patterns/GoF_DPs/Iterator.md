---
modified: 2026-02-09 14:20:59
---
**name** Known as iterator, curosr Enumeartor.
**Deccription** Access an item or a collection in a set one by one
**Goal** Separate moving through collections from the collection itself


![[Obsidian_Management/attachments/Pasted image 20260207225416.png]]
## implementation Choices
- Internal vs External
- Will your iterator tolerate collection changes
- How much functionality will the iterator have


## Examples

```cs
using System;
using System.Linq;
using System.Collections.Generic;
using System.ComponentModel;
using System.Security.Cryptography.X509Certificates;
using System.ComponentModel.DataAnnotations;
using System.Collections;


namespace MyProject;


class Program
{

    static int Main(string[] args)
    {
        var cinema = new CinemaHall();
        foreach (var seat in cinema)
        {
            Console.WriteLine($"Seat: {seat}");
        }
        return 0;

    }


    class CinemaEnumerator : IEnumerator<string>
    {
        // TODO: Define your state variables here.
        // Hint: You need a char for Row and int for Seat.
        // REMEMBER: Initialize them to a state "before" A1.
        char? row = null;
        int? seat = null;

        public CinemaEnumerator()
        {
            Reset(); // Good practice to put init logic in Reset and call it here
        }

        public string Current
        {
            get
            {
                // TODO: Return the string combination (e.g. "A1")
                return $"{row}{seat}"; ;
            }
        }

        object IEnumerator.Current => Current;

        public void Dispose() { }

        public bool MoveNext()
        {
            // TODO: 
            // 1. Increment the seat.
            // 2. If seat > 4, reset seat to 1 and move to next Row.
            // 3. Return false if we go past Row 'B'.
            if (seat == null || row == null)
            {
                seat = 1;
                row = 'A';
                return true;
            }
            else
            {
                if (row == 'D' && seat == 4) { return false; }

                seat = (seat++ % 4) + 1;
                if (seat == 1)
                {
                    switch (row)
                    {
                        case 'A':
                            row = 'B'; break;
                        case 'B':
                            row = 'C'; break;
                        case 'C':
                            row = 'D'; break;
                        case 'D':
                            return false;
                    }
                }

                return true;
            }
        }

        public void Reset()
        {
            row = null; seat = null;
        }
    }

    class CinemaHall : IEnumerable<string>
    {
        public IEnumerator<string> GetEnumerator()
        {
            return new CinemaEnumerator();
        }

        IEnumerator IEnumerable.GetEnumerator()
        {
            return GetEnumerator();
        }
    }

    class MonthWithDays
    {
        public string Date { get; set; }
        public int Days { get; set; }
    }
    class DaysInMonthEnumerator : IEnumerator<MonthWithDays>
    {
        private int year = 1;
        private int month = 1;
        // can be types / untyped version
        public MonthWithDays Current =>  new MonthWithDays()
        {
            Date = $"{year.ToString().PadLeft(4, '0')}-{month.ToString().PadLeft(2, '0')}",
            Days= DateTime.DaysInMonth(year, month)
        };
        
        object IEnumerator.Current => Current;

        // Clean up resources or events the enuemrator might need.
        public void Dispose()
        {
        }
        // boolean if enumerationsi complete
        public bool MoveNext()
        {
            month++;
            if (month > 12)
            {
                month = 1;
                year++;
            }
            return year < 5;
        }

        // return collection to its begining
        public void Reset()
        {
            month = 0;
            year = 1;
        }
    }

    class DaysInMonthCollection : IEnumerable<MonthWithDays>
    {
        public IEnumerator<MonthWithDays> GetEnumerator()
        {
            return new DaysInMonthEnumerator();
        }

        IEnumerator IEnumerable.GetEnumerator()
        {
            return GetEnumerator();
        }
    }
    
}
```


```cs
using System;
using System.Collections;
using System.Collections.Generic;

namespace IteratorPractice
{
    class Program
    {
        static void Main(string[] args)
        {
            // Shelf 0: 3 books
            // Shelf 1: 2 books
            // Shelf 2: 5 books
            int[] booksPerShelf = { 3, 2, 5 };

            var library = new Library(booksPerShelf);

            foreach (var book in library)
            {
                Console.WriteLine(book);
            }
        }
    }

    class LibraryEnumerator : IEnumerator<string>
    {
        private int[] _data;

        private int ShelfIndex = 0;
        private int BookIndex = 0;
        private bool start;


        // TODO: Define your state variables here.
        // Hint: You need to track which Shelf (index) and which Book (counter) you are on.

        public LibraryEnumerator(int[] data)
        {
            _data = data;
            this.Reset();
        }

        public string Current
        {
            get
            {
              return $"Shelf {ShelfIndex} Book {BookIndex}";
            }
        }

        object IEnumerator.Current => Current;

        public void Dispose() { }


        public bool MoveNext()
        {
            // 1. Handle Start (Logic remains same, but we need to find first VALID shelf)
            if (!start)
            {
                start = true;
                ShelfIndex = 0;
                BookIndex = 0;

                // EDGE CASE FIX: What if the very first shelf is empty?
                // We need to verify the starting spot is valid logic or "fast forward"
                // The easiest way? Just let the logic below handle the validation!
                // So we initialize to "Book -1" and let the normal flow correct it.
                BookIndex = -1;
            }

            // 2. Advance the book pointer
            BookIndex++;

            // 3. The "Fast Forward" Loop
            // While we are pointing at an invalid book (overflowing current shelf)...
            // (This handles BOTH switching to next shelf AND skipping empty shelves)
            while (ShelfIndex < _data.Length && BookIndex >= _data[ShelfIndex])
            {
                ShelfIndex++;   // Move to next shelf
                BookIndex = 0;  // Reset to first book
            }

            // 4. Did we run out of shelves?
            if (ShelfIndex >= _data.Length)
            {
                return false;
            }

            return true;
        }

        public void Reset()
        {
            ShelfIndex = 0;
            BookIndex = 0;
            start = false;
        }
    }

    class Library : IEnumerable<string>
    {
        private int[] _booksPerShelf;

        public Library(int[] counts)
        {
            _booksPerShelf = counts;
        }

        public IEnumerator<string> GetEnumerator()
        {
            return new LibraryEnumerator(_booksPerShelf);
        }

        IEnumerator IEnumerable.GetEnumerator()
        {
            return GetEnumerator();
        }
    }
}
```


```cs
using System;
using System.Collections.Generic;
namespace HPlusSports.Core
{
    public static class EnumerableExtensions
    {
        public static IEnumerable<TResult> FilterdSelect<T, TResult>(
            this IEnumerable<T> enumerable, 
            Func<T, bool> filter, 
            Func<T, TResult> fieldSelector)
        {
            foreach (var a in enumerable)
                if (filter(a)) yield return fieldSelector(a);            
        }
    }
}
```