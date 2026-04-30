---
aliases: 6bd07a73-721f-4345-accf-58690ae71c58
modified: 2025-12-10 11:23:42
---
# Conditionals

## If Statements

```cs
// && -> add, || -> or
if (conditionOne || conditionTwo) {
	return true;
} else {
	return false;
} else if (!conditionOne && !conditionTwo ) {
	return false;
}
```

## Switch Statements
```cs
string name = "Bob";

switch (name)
{
    case "Alice":
        Console.WriteLine("Hello Alice!");
        break;
    case "Bob":
        Console.WriteLine("Hey Bob!");
        break;
    default:
        Console.WriteLine("Who are you?");
        break;
}
```
```cs

string MyFunction(int value)
{
	switch(value)
	{
		// Pattern Matching
		case 1: return "one";
		case 2: return "two";
		// additional conditionals
		case > 10 : return "large number";
		default: return "unknown";
	}
}

// This is same as the above code.
// More declarative, functional programming

string MyFunctionA(int value)  =>
	value switch 
	{
		1 => "one",
		2 => "two",
		> 10 => "Large number",
		_ => "unknown"
	}

```