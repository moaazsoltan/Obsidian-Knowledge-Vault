---
tags:
  - python
  - binary_operators
aliases:
  - python_binary_operators
date: 2025-06-25
visit-later: true
created: 2025-08-05T21:17
updated: 2025-11-24T21:41
---
# Binary Numbers

[Binary numbers](https://en.wikipedia.org/wiki/Binary_number) are just "base 2" numbers. They work the same way as "normal" base 10 numbers, but with two symbols instead of ten.

- Base-2 (binary) symbols: `0` and `1`
- Base-10 (decimal) symbols: `0`, `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`

![](https://storage.googleapis.com/qvault-webapp-dynamic-assets/course_assets/OOUTUVo-904x350.png)

Each `1` in a binary number represents an ever-greater multiple of 2. In a 4-digit number, that means you have the eights place, the fours place, the twos place, and the ones place. Similar to how in decimal you would have the thousands place, the hundreds place, the tens place, and the ones place.

# Binary in Python

You can write an integer in Python using binary syntax using the `0b` prefix:

```python
print(0b0001)
# Prints 1

print(0b0101)
# Prints 5
```

Leading 0s are often added for visual consistency but do not change the value of a binary number.