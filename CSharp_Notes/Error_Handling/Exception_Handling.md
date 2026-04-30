---
tags:
  - csharp/errors
aliases:
  - Try Catch
  - Exceptions
  - Exception Handling
created: 2026-01-21
modified: 2026-04-30 17:38:09
---

# Exception Handling

[[Error_Handling_MOC|← Error Handling]]

---

## Basic try / catch / finally

```cs
try
{
    using var fileStream = File.OpenRead(filePath);
    var employee = JsonSerializer.Deserialize<Employee>(fileStream);
    Console.WriteLine($"Loaded: {employee}");
}
catch (Exception ex)
{
    Console.WriteLine($"Error: {ex.Message}");
}
finally
{
    // Always runs — use for cleanup that isn't handled by 'using'
    Console.WriteLine("Done.");
}
```

---

## Catching Specific Exceptions

> [!important] Order matters — put more specific exceptions **above** more general ones.

```cs
try
{
    using var fileStream = File.OpenRead(filePath);
    var employee = JsonSerializer.Deserialize<Employee>(fileStream);
}
catch (FileNotFoundException)
{
    Console.WriteLine("File not found");
}
catch (IOException ioex)
{
    Console.WriteLine($"IO Error: {ioex.Message}");
}
catch (JsonException jex) when (jex.Message.Contains("converted", StringComparison.OrdinalIgnoreCase))
{
    // 'when' clause — additional filter on the catch
    Console.WriteLine($"JSON conversion error: {jex.Message}");
}
catch (JsonException jex)
{
    Console.WriteLine($"General JSON error: {jex.Message}");
}
catch (Exception ex)
{
    Console.WriteLine($"Unexpected error: {ex.Message}");
}
```

---

## Throwing Exceptions

```cs
public static void ThrowExceptions(bool? shouldThrow)
{
    if (!shouldThrow.HasValue)
        throw new ArgumentNullException(nameof(shouldThrow));

    if (shouldThrow.Value)
        throw new InvalidOptionException("I was told to throw this!");

    Console.WriteLine("No exceptions thrown.");
}
```

> [!warning] Don't throw `System.Exception` directly — it's too vague and provides no context. Always use or create a more specific type.

---

## Rethrowing

```cs
try
{
    DoWork();
}
catch (Exception ex)
{
    Console.WriteLine(ex); // log it
    throw;    // ✅ preserves the original stack trace
    // throw ex; ❌ resets the stack trace to this line
}
```

---

## Exception Wrapping / Translation

Used to hide low-level details while preserving context for debugging.

```cs
public static int FindLargest(int[] numbers, Solver solve)
{
    try
    {
        return solve.FindLargest(numbers);
    }
    catch (IndexOutOfRangeException ex)
    {
        // Wrap: translate low-level to meaningful application error
        throw new ApplicationException("Solver encountered an index error.", ex);
    }
    catch (NullReferenceException ex)
    {
        throw new ArgumentNullException("Solver encountered a null reference.", ex);
    }
}
```

> [!info] **Why wrap?**
> 1. **Abstraction** — callers don't need to know about internal implementation details
> 2. **Preserving context** — the original exception is attached as `InnerException`

---

## throw vs throw ex

| | Stack trace |
|---|---|
| `throw;` | ✅ Original — points to where it actually happened |
| `throw ex;` | ❌ Reset — points to this catch block |

**Always prefer bare `throw;` when rethrowing.**

---

## Async Exception Handling

```cs
// AggregateException wraps multiple task exceptions
try
{
    await Task.WhenAll(task1, task2);
}
catch (AggregateException ae)
{
    foreach (var ex in ae.InnerExceptions)
        Console.WriteLine(ex.Message);
}
```

---

## BCL Hierarchy (quick reference)

```
Exception
├── SystemException
│   ├── ArgumentException
│   │   └── ArgumentNullException
│   ├── InvalidOperationException
│   ├── IOException
│   │   └── FileNotFoundException
│   ├── IndexOutOfRangeException
│   ├── NullReferenceException
│   └── FormatException
└── ApplicationException  ← base for app-level custom exceptions
```

---

## Related Notes

- [[Custom_Exceptions|Custom Exceptions]]
- [[../Concurrency/Async_Await|Async & Await — AggregateException]]
