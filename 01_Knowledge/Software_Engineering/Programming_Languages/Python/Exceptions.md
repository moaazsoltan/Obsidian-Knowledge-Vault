---
aliases: 2d4b9608-5730-452f-930d-aaba534d53d0
modified: 2026-02-17 11:14:40
---
##### Code
```python
import sys

try:
    x = int(input("x: "))
    y = int(input("y: "))
except ValueError:
    print("Error: Invalid input")
    sys.exit(1)

try:
    result = x / y
except ZeroDivisionError:
    print("Error: Cannot divide by 0")
    sys.exit(1)

print(f"x / y = {result}")

```
