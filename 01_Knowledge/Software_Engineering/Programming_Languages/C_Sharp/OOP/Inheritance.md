---
aliases: f0a28b2e-2b1f-4d55-a48d-aec947d820e5
modified: 2025-12-10 11:23:38
---
# Inheritance

```cs
class Chef {
	// Virtual here means the function can be overriden in any subclass
	// AKA subclasses can change the functionality
	public virtual void MakeSpecialDish() 
	{
		Console.WriteLine("The Chef makes Special Dish")
	}
}

class ItalianChef: Chef // Not Italian Chef inherits from Chef => all its functionality
{
	public override void MakeSpecialDish() 
	{
		Console.WriteLine("The Chef makes Chicken parm")
	}
	public void MakePaste() 
	{
		Console.WriteLine("The Chef Makes bbq ribs")
	}
}
```
