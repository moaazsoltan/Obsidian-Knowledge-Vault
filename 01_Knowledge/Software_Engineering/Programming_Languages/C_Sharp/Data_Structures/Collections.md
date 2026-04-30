---
tags:
aliases:
created: 2026-01-20 21:52:20
modified: 2026-02-21 13:49:16
visit-later: true
parent:
uid:
---
## ArrayList
> An `ArrayList` is an older C# collection that stores everything as an `object`. It doesn't care if you put in a string, a number, or a `Person`.


```cs
using Essentials2.Library;

string[] names = new string[2];
names[0] = "matt";
names[1] = "milner";

Console.WriteLine("Hello {0} {1}", names);

var al = new System.Collections.ArrayList(2);
al.Add("First");

al.AddRange(new string[] { "Second", "Third", "Fourth" });

Console.WriteLine($"Collection size is {al.Count}");

Console.WriteLine("Indexed item from collection [2]: {0}", al[2]);

Console.WriteLine("All items in the list:");
foreach (var item in al)
{
    Console.WriteLine(item);
}

```

## Queue & Stack
```cs
namespace Essentials2.Library
{
    public static class CollectionSamples
    {
        public static void Queue()
        {
            var q = new System.Collections.Queue();
            q.Enqueue("firstItem");
            q.Enqueue("secondItem");

            string? item = null;

            Console.WriteLine("Using a Queue");
            while ((item = (string?)q.Dequeue()) != null)
            {
                Console.WriteLine(item);
                if (q.Count <= 0)
                    break;
            }
        }

        public static void Stack()
        {
	        // Generic
            var stk = new System.Collections.Generic.Stack<string>();
            stk.Push("firstItem");
            stk.Push("secondItem");

            string? stkItem = null;
            Console.WriteLine();
            Console.WriteLine("Using a stack");

            while ((stkItem = stk.Pop()) != null)
            {
                Console.WriteLine(stkItem);
                if (stk.Count <= 0)
                    break;
            }
        }
    }
}
```

## Original DotNet Types
- ! Obsolete 
![[Obsidian_Management/attachments/Pasted image 20260120225154.png|750]]


## Generic Collection Types
![[Obsidian_Management/attachments/Pasted image 20260120225238.png|750]]

### Converting to Modern
```cs
   public static void Stack()
	{
		// Generic
		var stk = new System.Collections.Generic.Stack<string>();
		stk.Push("firstItem");
		stk.Push("secondItem");

		string? stkItem = null;
		Console.WriteLine();
		Console.WriteLine("Using a stack");

		while ((stkItem = stk.Pop()) != null)
		{
			Console.WriteLine(stkItem);
			if (stk.Count <= 0)
				break;
		}
	}
```

### Working with collections
```cs
using System.Collections.Specialized;

namespace Essentials2.Library
{
    public static class CollectionSamples
    {
        public static void Queue()
        {
            var q = new System.Collections.Queue();
            q.Enqueue("firstItem");
            q.Enqueue("secondItem");

            string? item = null;

            Console.WriteLine("Using a Queue");
            while ((item = (string?)q.Dequeue()) != null)
            {
                Console.WriteLine(item);
                if (q.Count <= 0)
                    break;
            }
        }

        public static void Stack()
        {
            var stk = new System.Collections.Generic.Stack<string>();
            stk.Push("firstItem");
            stk.Push("secondItem");

            string? stkItem = null;
            Console.WriteLine();
            Console.WriteLine("Using a stack");

            while ((stkItem = stk.Pop()) != null)
            {
                Console.WriteLine(stkItem);
                if (stk.Count <= 0)
                    break;
            }
        }

        private static List<Customer> customers;

        static CollectionSamples()
        {
            //initialize new customers and add to list
            customers = new List<Customer>();

            for (int i = 1; i < 11; i++)
            {
                customers.Add(
                    new Customer { Id = i, 
                    FirstName = i.ToString(), 
                    LastName = "Customer",
                    CreateDate = new DateOnly(2021,10,i)});
            }
        }
       
        public static void Indexing()
        {
            //get an item at a specific index
            var customerThree = customers[2];
            Console.WriteLine($"Found customer {customerThree.Id} at index 2");

            //check if a collection contains an item
            string doesContain = customers.Contains(customerThree) ? "does" : "doesn't";
            Console.WriteLine($"Customers {doesContain} contain this customer.");
            //FOLLOW UP: What if you created a new customer object with the same property values?
            //FOLLOW UP: Same as before, but what if customer was a record type or value type instead of a class?

            //use a predicate to find an item in the collection
            var customerSeven = customers.Find(CustomerIsMatch);
            
            if(customerSeven != null)
            {
                Console.WriteLine($"Found customer {customerSeven.Id}");
            }
            else
            {
                Console.WriteLine("No customer found with that ID.");
            }

        }

        private static bool CustomerIsMatch(Customer c)
        {
            return c.Id == 7;
            //FOLLOW UP: What happens if your expression matches more than one item?
        }

        public static void Iterating()
        {
            //reverse the order of the list
            customers.Reverse();

            IEnumerator<Customer> custEnum = customers.GetEnumerator();
            while (custEnum.MoveNext())
            {
                Customer current = custEnum.Current;
                Console.WriteLine($"{current.FirstName} {current.LastName}");
            }

            //sort the customers
            customers.Sort();  // or in our case, Reverse would do the same

            //or using foreach
            foreach (var customer in customers)
            {
                Console.WriteLine($"{customer.FirstName} {customer.LastName}");
            }
        }

        public static void Dictionary()
        {
            Dictionary<string, Person> people =
                new Dictionary<string, Person>();

            people.Add("m", new Person
            {
                FirstName = "matt",
                LastName = "milner",
                Age = 50,
                Id = 1
            });

            people.Add("l", new Person
            {
                FirstName = "larry",
                LastName = "lawnmower",
                Age = 37,
                Id = 2
            });
            //FOLLOW UP: use the TryAdd method to try to add this person
            //people.Add("l", new Person
            //{
            //    FirstName = "leticia",
            //    LastName = "lawnmower",
            //    Age = 37,
            //    Id = 3
            //});

            //check for key
            bool keyFound = people.ContainsKey("m");

            //access entry by key
            if (keyFound)
            {
                var person = people["m"];
                Console.WriteLine($"Person with key 'm': {person.FirstName}");
            }
            //FOLLOW UP: use the TryGetValue method to accomplish safe indexing

            foreach (var item in people)
            {
                Console.WriteLine(
                    $"Item key: {item.Key}\tItem value: {item.Value.FirstName} {item.Value.LastName}");
            }
        }
        public static void NameValue()
        {
            var items = new NameValueCollection();
            items.Add("m", "matt");
            items.Add("l", "leticia");
            items.Add("l", "larry");

            foreach (var item in items.AllKeys)
            {
                Console.WriteLine(items[item]);
            }
        }

        public static void Concurrent()
        {
            var bag = new System.Collections.Concurrent.ConcurrentBag<Person>();

            bag.Add(new Person
            {
                FirstName = "matt",
                LastName = "milner",
                Age = 50,
                Id = 1
            });

            bag.Add(new Person
            {
                FirstName = "larry",
                LastName = "lawnowner",
                Age = 25,
                Id = 2
            });

            foreach (var item in bag)
            {
                Console.WriteLine(item.FirstName);
            }
        }
    }
}
```

### Dictionary Example
```cs

Dictionary<int, string> dict = new Dictionary<int, string>();

for (int i = 0; i < 10; i++)
{
    dict[i] = i.ToString();
}


var return_value = dict.ContainsKey(5);

string? value;
var return_value2 = dict.TryGetValue(12, out value);

Console.WriteLine($"var return_value = dict.ContainsKey(5); => {return_value} ");
Console.WriteLine($"string? value;\r\nvar return_value2 = dict.TryGetValue(5, out value); => return_value2 = {return_value2}, value = {value?? "null"}");

foreach (var item in dict)
{
    Console.WriteLine($"{item.Key}: {item.Value}");
}

```

## Queue
>FIFO
```cs
Queue<int> q = new Queue<int>();
int current;
q.TryDequeue(out current);

```

### Binary Number Generator
```cs
class Program
{
    // The Entry Point
    static void Main(string[] args)
    {
        GenerateBinaryNumbers(5);
        GenerateBinaryNumbers(-2);
        GenerateBinaryNumbers(-0);
        GenerateBinaryNumbers(2);
        GenerateBinaryNumbers(8);
    }

    static public void GenerateBinaryNumbers(int n)
    {
        Queue<int> q = new Queue<int>();
        q.Enqueue(1);

        for (int i = 0; i < n; i++)
        {
            int current = q.Dequeue();
            Console.WriteLine(current);
            q.Enqueue(current * 10);
            q.Enqueue(current * 10 + 1);

        }

        Console.WriteLine();
    }
    
    
        public static int[] GenerateBinaryNumbers(int n) {
        int[] result = new int[n];
        if (n == 0)
            return result;

        Queue<int> q = new Queue<int>();
        q.Enqueue(1);

        for (int i = 0; i < n; i++)
        {
            int current = q.Dequeue();
            result[i] = current;
            q.Enqueue(current * 10);
            q.Enqueue(current * 10 + 1);

        }

        return result;
    }

}
```
## Stack
> LIFO

```cs
Push,Pop, Peek,TryPeek
```

## Dictionary VS Hashtable

| Dictionary                                 | Hashtable                           |
| ------------------------------------------ | ----------------------------------- |
| Generi colelction                          | Nongeneric                          |
| Type safety                                | No type safety                      |
| Invalid key results in error               | Invalid key result results in nuull |
| Thread safe only for public static members | Thread safe                         |
| Preserves order                            | doesn't preserve order              |
|                                            |                                     |
## Hashset
#### 1. Guaranteed Uniqueness

If you try to add an item that already exists in the HashSet, it simply ignores the request. It won’t crash, but it won’t add the duplicate either. This makes it perfect for tasks like filtering out duplicate emails or user IDs.

#### 2. Lightning Fast Lookups (Performance)

This is the "Hash" part of the name. When you put an item into the set, C# calculates a "hash code" (a unique digital fingerprint) for it. When you want to find that item later, C# goes straight to that fingerprint location.

- **List:** To find an item, the computer has to check the first item, then the second, then the third, until it finds a match. (Slow for big lists).
    
- **HashSet:** The computer jumps instantly to the item's location. (Extremely fast, regardless of how much data you have).