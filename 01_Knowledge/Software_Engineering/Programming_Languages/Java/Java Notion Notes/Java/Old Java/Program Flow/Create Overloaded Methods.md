---
modified: 2026-02-17 11:14:48
---
> Methods with the same name that have different signatures as in different number of inputs. Distinguished by the number and type of parameters in addition to the name of the method.
  
# Having an undefined number of arguments
```Java
private static double addValues(int... values) {
        int result = 0;
        for (var value : values) {
            result += value;
        }
        return result;
    }
```