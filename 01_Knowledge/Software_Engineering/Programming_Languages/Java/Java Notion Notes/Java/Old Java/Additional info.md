---
modified: 2026-02-17 11:15:15
---
# Immutability
_Immutability._ An _immutable_ data type has the property that the value of an object never changes once constructed. By contrast, a _mutable_ data type manipulates object values that are intended to change. Java's language support for helping to enforce immutability is the final modifier. When you declare a variable to be final, you are promising to assign it a value only once, either in an initializer or in the constructor. Code that could modify the value of a final variable leads to a compile-time error.
# _Assertions_
_Assertions_ are boolean expressions which verify assumptions that we make _within_ code we develop. If the expression is false, the program will terminate and report an error message. For example, suppose that you have a computed value that you might use to index into an array. If this value were negative, it would cause an ArrayIndexOutOfBoundsException sometime later. But if you write the code
```Java
assert index >= 0;
```