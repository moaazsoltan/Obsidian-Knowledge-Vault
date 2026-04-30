---
tags:
  - csharp/errors
aliases:
  - Custom Exceptions
created: 2026-02-09
modified: 2026-04-30 17:38:09
---

# Custom Exceptions

[[Error_Handling_MOC|← Error Handling]]

---

## Why Create Custom Exceptions?

- Communicate **domain-specific errors** clearly
- Allow callers to catch your error type specifically
- Carry additional data (properties) that generic exceptions can't

---

## Minimum Required Template

```cs
[Serializable] // allows .NET framework to serialise the exception
public class InvalidOptionException : Exception
{
    public InvalidOptionException() : base() { }

    public InvalidOptionException(string message) : base(message) { }

    public InvalidOptionException(string message, Exception innerException)
        : base(message, innerException) { }

    // Required for serialisation (cross-AppDomain marshalling)
    protected InvalidOptionException(SerializationInfo info, StreamingContext ctx)
        : base(info, ctx) { }
}
```

> [!important] Always include all **four constructors**. The .NET framework uses them internally — missing one can cause crashes in unexpected scenarios (remoting, serialisation across domains).

---

## Usage

```cs
// Throwing your custom exception
throw new InvalidOptionException("The provided option is not valid.");

// Wrapping another exception
catch (ArgumentException ex)
{
    throw new InvalidOptionException("Option parsing failed.", ex);
}

// Catching it specifically
catch (InvalidOptionException ex)
{
    Console.WriteLine($"Invalid option: {ex.Message}");
}
```

---

## Adding Custom Properties

```cs
[Serializable]
public class ValidationException : Exception
{
    public string FieldName { get; }
    public object AttemptedValue { get; }

    public ValidationException(string fieldName, object attempted, string message)
        : base(message)
    {
        FieldName      = fieldName;
        AttemptedValue = attempted;
    }

    public ValidationException(string message, Exception inner) : base(message, inner) { }
    public ValidationException() : base() { }
    public ValidationException(string message) : base(message) { }
    protected ValidationException(SerializationInfo info, StreamingContext ctx) : base(info, ctx) { }
}
```

---

## Naming Convention

End the class name with `Exception`:

```
InvalidOptionException   ✅
OrderNotFoundException   ✅
PaymentFailedException   ✅
```

---

## Related Notes

- [[Exception_Handling|Exception Handling]]
