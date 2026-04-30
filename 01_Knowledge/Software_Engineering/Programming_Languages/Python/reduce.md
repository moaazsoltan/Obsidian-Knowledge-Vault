---
aliases: 96e63024-784e-4c0a-9f92-8ed0488b7f4b
modified: 2026-02-17 11:14:31
---
```python
from functools import reduce

def to_asii_code(inp:str) -> list[int]:
    return [ord(c) for c in inp]

def from_ascii_codes(inp:list[int]) -> str:
    return reduce(lambda x, y: x+chr(y), inp, "") 

```
