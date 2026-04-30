---
notion-id: 16974275-8ce5-817e-a8f1-e7137f6cb55a
modified: 2025-12-19 20:43:11
---
> **A Reference is immutable. Not a variable a trick of syntax**

> [!tip] 💡
> References are aliases to existing variables. So a reference becomes an alternative name for a variable. To declare a reference, you simply use the type you want followed by ampersand.

References do not need to be dereferences to access the variable, unlike a pointer.
References are not Pointers OR Objects.
**
References do not have an address, meaning:**
-there are no arrays of references 
-pointers to references 
-references to references, possible but it would be an alias to the same variable

A reference cannot be null, it cannot be uninitialized and it cannot be changed to refer to another variable.

References do not pass a copy.

> The downside is that unless you look at the function signature, there is no way of knowing that you're passing a reference. If I'm just looking at this, **I don't know that it's a reference **
and so there's no way of knowing that I've got these side effects. **[pretty opinionated as references can be quite useful]
**
So the solution is to use const references as often as possible.

```c++
const int & f (const int &) {
	return i;
}
// This stops it being possible to change to modify the return value
```


```c++
int& my_ref = my_int;
```
## Pointers vs. References
## When to use References