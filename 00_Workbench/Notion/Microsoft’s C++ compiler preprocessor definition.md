---
notion-id: 16974275-8ce5-81b4-889e-c0aeec1ac754
modified: 2025-12-22 10:50:14
---
> [!tip] 💡
> Generates warning cuz their C++ compiler is older than the standard 
To use the stand we must add some preprocessor definition:

```c++
_CRT_SECURE_NO_WARNINGS=1
_HAS_ITERATOR_DEBUGGING=0
```
