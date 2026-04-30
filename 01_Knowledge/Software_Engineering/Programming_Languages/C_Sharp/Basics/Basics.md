---
tags:
aliases:
created: 2026-01-18 18:10:02
modified: 2026-01-19 18:30:27
visit-later: true
parent:
uid:
---
## Primitive Data Types

```cs
// Declare some basic value type variables

int i = 10;

float f = 2.0f;

decimal d = 10.0m;

bool b = true;

char c = 'c';

  

// Declare a string - it's a collection of characters

string str = "a string";

  

// Declare an implicit variable

var x = 10;

var z = "Hello!";

  

// TODO: Declare an array of values

int[] vals = new int[5];

string[] strs = {"one", "two", "three"};

  
  

// TODO: Print the values using a Formatting String

Console.WriteLine($"{0},{1},{2},{3},{4},{5},{6},{7}", i, f, d, b, c, x, z, str);

  
  

// TODO: "null" means "no value"

object obj = null;

Console.WriteLine(obj);

  

// TODO: Implicit conversion between types

long bignum;

bignum = i;

  

// TODO: Explicit conversions

float i_to_f = (float)i;

Console.WriteLine("{0}", i_to_f);

  

int f_to_i = (int)f;

Console.WriteLine("0", f_to_i);
```

## operators
```cs
using System;

namespace Operators
{
    class Program
    {
        static void Main(string[] args)
        {

            // Declare some variables to excercise the operators

            int x=10, y=5;

            string a="abcd", b="efgh";

  

            // Basic math operators are +, -, /, *

            Console.WriteLine("----- Basic Math -----");

            Console.WriteLine((x / y) * x);

            Console.WriteLine(a + b);

  

            // Increment / decrement operators

            Console.WriteLine("----- Shorthand -----");

            x++;

            y--;

            Console.WriteLine(x);

            Console.WriteLine(y);

  

            // Operators can be shorthand: a = a + b

            a += b;

            Console.WriteLine(a);

  

            // Logical operators &&, ||

            Console.WriteLine("----- Logic Operators -----");

            Console.WriteLine(x > y && y >= 5);

            Console.WriteLine(x > y || y >= 5);

  

            // null-coalescing operators

            string str = null;

            // the ?? operator uses left operand if not null, or right one if it is

            Console.WriteLine(str ?? "Unknown string");

            // the ??= operator assigns the right operand if the left one is null

            // it replaces the code:

            // if (variable is null) {

            //    variable = somevalue;

            // }

            str ??= "New string";

            Console.WriteLine(str);

        }

    }

}
```

## Comments
```cs
using System;
  
namespace Comments
{
    class Program
    {

        /// XML Comments are used to help provide documentation
        /// They start with triple-slashes and have a special syntax
        /// <summary>
        /// This is the main sample application function.
        /// </summary>
        /// <param name='args'>An array of string arguments from the command line</param>
        /// <returns>
        /// No return value
        /// </returns>
        static void Main(string[] args)
        {
            // Single line comments start with two slashes
            // You can have as many of these as you want
            Console.WriteLine("Hello World!");
            /* Multiple line comments start with a slash and star
            and can continue for several lines
            until a closing star and slash are encountered */
        }
    }
}
```

### Comments Generation via project file
```cs
<Project Sdk="Microsoft.NET.Sdk">


  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net7.0</TargetFramework>
    <GenerateDocumentationFile>true</GenerateDocumentationFile>
    <DocumentationFile>Comments.xml</DocumentationFile>
  </PropertyGroup>

  

</Project>
```

## Exception Handling
```cs
using System;

namespace Exceptions
{
    class Program
    {
        static void Main(string[] args)
        {
            int x = 100;
            int y = 10;
            int result;

            try {
                if (x > 1000) {
                    throw new ArgumentOutOfRangeException("x","x has to be 1000 or less");
                }
                result = x / y;
                Console.WriteLine("The result is: {0}", result);
            }
            catch (DivideByZeroException e) {
                Console.WriteLine("Whoops!");
                Console.WriteLine(e.Message);
            }
            catch (ArgumentOutOfRangeException e) {
                Console.WriteLine("Sorry, 1000 is the limit");
                Console.WriteLine(e.Message);
            }
            finally {
                Console.WriteLine("This code always runs.");
            }
        }
    }
}
```


## Strings
### String Operations
```cs 
using System;

namespace Operations
{
    class Program
    {
        static void Main(string[] args)
        {
            // Declare some strings for the exercises
            string outstr;
            string str1 = "The quick brown fox jumps over the lazy dog.";
            string str2 = "This is a string";
            string str3 = "THIS is a STRING";
            string[] strs = {"one", "two", "three", "four"};

            // Length of a string 
            Console.WriteLine(str1.Length);

            // Access individual characters
            Console.WriteLine(str1[14]);

            // iterate over a string like any other sequence of values
            foreach (Char ch in str1) {
                Console.Write(ch);
                if (ch == 'b') {
                    Console.WriteLine();
                    break;
                }
            }

            // String Concatenation         
            outstr = String.Concat(strs);
            Console.WriteLine(outstr);

            // Joining strings together with Join
            outstr = String.Join('.', strs);
            Console.WriteLine(outstr);
            outstr = String.Join("---", strs);
            Console.WriteLine(outstr);

            // String Comparison
            // Compare will perform an ordinal comparison and return:
            // < 0 : first string comes before second in sort order
            // 0 : first and second strings are same position in sort order
            // > 0 : first string comes after the second in sort order
            int result = String.Compare(str2, "This is a string");
            Console.WriteLine("{0}", result);

            // Equals just returns a regular Boolean
            bool isEqual = str2.Equals(str3);
            Console.WriteLine("{0}", isEqual);

            // String Searching
            Console.WriteLine("{0}", str1.IndexOf('e'));
            Console.WriteLine("{0}", str1.IndexOf("fox"));

            Console.WriteLine("{0}", str1.LastIndexOf('e'));
            Console.WriteLine("{0}", str1.LastIndexOf("the"));

            outstr = str1.Replace("fox", "cat");
            Console.WriteLine("{0}", outstr);
            Console.WriteLine("{0}", outstr.IndexOf("fox"));
        }
    }
}

```

### String Formatting
```cs
using System;

namespace Formatting
{
    class Program
    {
        static void Main(string[] args)
        {
            int[] quarters = {1,2,3,4};
            int[] sales = {100000, 150000, 200000, 225000};
            double[] intlMixPct = {.386, .413, .421, .457};
            string str1 = "TestStr";
            int val1 = 1234;
            decimal val2 = 1234.5678m;

            // Basic Formatting information
            Console.WriteLine("{0}", str1);

            // Specifying Numerical formatting
            // General format is {index[,alignment]:[format]}
            // Common types are N (Number), G (General), F (Fixed-point), 
            // E (Exponential), D (Decimal), P (Percent), X (Hexadecimal),
            // C (Currency in local format)
            Console.WriteLine("{0:D}, {0:N}, {0:F}, {0:G}", val1);
            Console.WriteLine("{0:E}, {0:N}, {0:F}, {0:G}", val2);

            // Add a number after the format to specify precision
            Console.WriteLine("{0:D6}, {0:N2}, {0:F1}, {0:G3}", val1);

            // Formatting with alignment and spacing
            Console.WriteLine("Sales by Quarter:");
            Console.WriteLine("{0,12} {1,12} {2,12} {3,12}",quarters[0],quarters[1],quarters[2],quarters[3]);
            Console.WriteLine("{0,12:C0} {1,12:C0} {2,12:C0} {3,12:C0}",sales[0],sales[1],sales[2],sales[3]);
            Console.WriteLine("International Sales:");
            Console.WriteLine("{0,12:P0} {1,12:P0} {2,12:P1} {3,12:P2}",intlMixPct[0],intlMixPct[1],intlMixPct[2],intlMixPct[3]);
        }
    }
}
```


### String Interpolation
```cs
using System;

namespace StringInterpolation
{
    class Program
    {
        static void Main(string[] args)
        {
            // Declare some variables
            string make = "Mercedes-Benz";
            string model = "G Class";
            int year = 2020;
            float miles = 8_450.27f;
            decimal price = 60_275.0m;

            // Output information using formatting
            Console.WriteLine("This car is a {0} {1} {2}, with {3} miles and costs ${4}",
                year, make, model, miles, price);

            // Using string interpolation
            Console.WriteLine($"This car is a {year} {make} {{{model}}}, with {miles} miles and costs {price:C2}");

            // With inline expressions
            Console.WriteLine($"This car is a {year} {make} {{{model}}}, with {miles *1.6:F2} kilometers and costs {price:C2}");
        }
    }
}
```

### String builder
> Better for memory usage / performance. Build a string then serialise it into a single string.

```cs

class Program
{
    static void Main(string[] args)
    {
		// Initial, maximum string capacity
        StringBuilder sb = new StringBuilder("Initial String. ", 200);
        int jumpCount = 10;
        string[] animals = {"goats", "cats", "pigs"};
        
        // print some basic stats about the StringBuilder
        Console.WriteLine($"Capacity: {sb.Capacity}; Length: {sb.Length}");

        // Add some strings to the builder using Append
        sb.Append("The quick brown fox ");
        sb.Append("jumps over the lazy dog.");

        // AppendLine can append a line ending
        sb.AppendLine();

        // AppendFormat can be used to append formatted strings
        sb.AppendFormat("He did this {0} times.", jumpCount);
        sb.AppendLine();

        // AppendJoin can iterate over a set of values
        sb.Append("He also jumped over ");
        sb.AppendJoin(",", animals);

        // Modify the content using Replace
        sb.Replace("fox", "cat");

        // Insert content at any index
        sb.Insert(0, "This is the ");

        Console.WriteLine($"Capacity: {sb.Capacity}; Length: {sb.Length}");
        
        // Convert to a single string
        Console.WriteLine(sb.ToString());
    }
}

```

### Parsing
```cs
    class Program
    {
        static void Main(string[] args)
        {
            string numStr1 = "1";
            string numStr2 = "2.00";
            string numStr3 = "3,000";
            string numStr4 = "3,000.00";

            // The Parse function attempts to parse a string into a number
            // but it might throw an exception, so we need to catch that
            int targetNum;
            try {
                // Use Parse to try a simple integer
                targetNum = int.Parse(numStr1);
                Console.WriteLine($"{targetNum}");

                // Use Parse to try a floating point number
                // This only works if the decimal value is 0
                targetNum = int.Parse(numStr2, NumberStyles.Float);
                Console.WriteLine($"{targetNum}");

                // Use Parse to try a number with thousands marker
                targetNum = int.Parse(numStr3, NumberStyles.AllowThousands);
                Console.WriteLine($"{targetNum}");

                // Use Parse to try a number with thousands marker AND decimal
                targetNum = int.Parse(numStr4, NumberStyles.AllowThousands | NumberStyles.Float);
                Console.WriteLine($"{targetNum}");

                // This works with other types too, like bool
                Console.WriteLine($"{bool.Parse("True")}");

                // Or floating point numbers
                Console.WriteLine($"{float.Parse("1.235"):F2}");
            }
            catch {
                Console.Write("Conversion failed");
            }

            // The TryParse function is similar but handles the exceptions for us
            bool succeeded = false;
            succeeded = Int32.TryParse(numStr1, out targetNum);
            if (succeeded) {
                Console.WriteLine($"{targetNum}");
            }
        }
    }
```

### Filtering
```cs
char.IsPunctuation(c); char.IsWhiteSpace(c); char.IsLetterOrDigit(c);
```


## Functions
### Default Params
```cs
using System;

// Functions can provide default values for their parameters
void PrintWithPrefix(string thestr, string prefix="")
{
    Console.WriteLine($"{prefix} {thestr}");
}

// Test the default parameters
PrintWithPrefix("Hello there!");
PrintWithPrefix("Hello there!", ">: ");

// Call with named params
PrintWithPrefix(prefix: "% ", thestr: "Hello there!");

```

### Reference & Out parameters
```cs
  class Program {
        // Ordinary value arguments cannot be modified by the function
        // because they are a copy of the original value
        static void TestFunc1(int arg1) {
            arg1 += 10;
            Console.WriteLine($"{arg1}");
        }

        // Arguments that are passed by reference can be modified
        // by the function and reflected back to the caller
        static void TestFunc2(ref int arg1) {
            arg1 += 10;
            Console.WriteLine($"{arg1}");
        }

        // The "out" keyword means that the parameter returns a value and is not
        // used to supply data to the function
        static void PlusTimes(int arg1, int arg2, out int sum, out int product) {
            sum = arg1 + arg2;
            product = arg1 * arg2;
        }

        static void Main(string[] args) {
            int val1 = 10;
            int val2 = 20;

            // Functions don't normally modify value arguments
            TestFunc1(val1);
            Console.WriteLine($"{val1}");

            // Using the "ref" keyword, arguments can be passed by reference
            // which allows the function to modify them
            TestFunc2(ref val1);
            Console.WriteLine($"{val1}");

            // The "out" keyword can be used to indicate that an argument
            // is intended to return a value and is not an input
            int a, b;
            PlusTimes(val1, val2, out a, out b);
            Console.WriteLine($"{a}, {b}");
        }
    }
```

### Tuples
```cs
    class Program
    {
        static void Main(string[] args)
        {
            // Tuples are grouped values added in C# 7
            (int a, int b) tup1 = (5, 10);
            var tup2 = ("Some text", 10.5);

            // Tuple values are mutable
            tup1.b = 20;
            tup2.Item1 = "New String";

            Console.WriteLine($"{tup1.a},{tup1.b}");
            Console.WriteLine($"{tup2.Item1},{tup2.Item2}");

            // Functions can work with tuples
            (int, int) result = PlusTimes(6, 12);
            Console.WriteLine($"Sum: {result.Item1}, Product: {result.Item2}");
        }

        // Functions can return multiple values using tuples
        static (int, int) PlusTimes(int a, int b) {
            return (a+b, a*b);
        }
    }
```


## Classes
```cs
using System;

namespace Properties
{
    // classes have a name, unique within the namespace
    class Book
    {
        // classes have instance variables to hold data
        private string _name;
        private string _author;
        private int _pagecount;

        // classes have one or more constructors
        public Book(string name, string author, int pages) {
            _name = name;
            _author = author;
            _pagecount = pages;
        }

        // use Properties to implement access to our internal data
        // This is called a Property with a "backing field"
        public string Name {
            get {
                return _name;
            }
            set {
                _name = value;
            }
        }

        // There's a shorthand way of writing these using the => operator
        // to create "expression-bodied" properties
        public string Author {
            get => _author;
            set => _author = value;
        }

        public int Pagecount {
            get => _pagecount;
            set => _pagecount = value;
        }

        // You can omit the get or set if you want to prevent
        // modification or reading the value, or if you want to create
        // a "computed property" from other fields
        public string Description {
            get => $"{Name} by {Author}, {Pagecount} pages";
        }

        // Properties can be auto-generated - if there's no
        // backing field, the property can hold the data
        public string ISBN {
            get; set;
        }
        public decimal Price {
            get; set;
        }
    }
}

```


### Inheritance
```cs
using System;

class Publication
    {
        private string _name;

        public Publication(string name, int pagecount, decimal price) {
           _name = name;
           PageCount = pagecount;
           Price = price;
        }

        // The PageCount property has no backing field
        public int PageCount {
            get; set;
        }

        public decimal Price {
            get; set;
        }

        public string Name {
            // return the name
            get { return _name; }
            
            // use the setter to validate the new property value
            set {
                if (value == "") {
                    throw new ArgumentException("Name cannot be blank");
                }
                _name = value;
            }
        }

        // use the "virtual" keyword to indicate that a method
        // can be overridden by subclasses to customize behavior
        public virtual string GetDescription() {
            return $"{Name}, {PageCount} pages";
        }
    }




// Declare "Book" as a subclass of Publication
class Book : Publication {
	private string _author;

	// use the base() keyword to initialize the base class
	public Book(string name, string author, int pagecount, decimal price)
		: base(name, pagecount, price) {
		_author = author;
	}

	public string Author {
		get => _author;
		set => _author = value;
	}
	
	// use the override keyword to override a base class method
	public override string GetDescription() {
		return $"{Name} by {Author}, {PageCount} pages";
	}
}

```

### String Representation
```cs
using System;

namespace StringRep {
    class Book {
        public string Name { get; set; }
        public string Author { get; set; }
        public int PageCount { get; }

        public Book(string name, string author, int pages) {
            Name = name;
            Author = author;
            PageCount = pages;
        }

        // The ToString method generates a string represenation of the object
        public override string ToString() {
            return $"Book: {Name} by {Author}";
        }

        // ToString can be overloaded to give different format versions
        // Notice that this version is NOT an override function
        public string ToString(char format) {
            if (format == 'B') {
                return $"Book: {Name}:{Author}";
            }
            else if (format == 'F') {
                return $"Book: {Name} by {Author} is {PageCount} pages";
            }
            else {
                return ToString();
            }
        }
    }
}
```

