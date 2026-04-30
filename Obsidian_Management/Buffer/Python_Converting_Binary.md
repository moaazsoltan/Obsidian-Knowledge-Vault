---
tags:
  - binary_operators
  - data_conversion
aliases: 77deff26-35fe-49f5-9b5e-e010ada40f36
created: 2025-07-06 00:47:40
modified: 2025-07-06 00:47:40
visit-later: true
parents: '`= this.file.inlinks.map(l => l.file.link).join(", ")`'
children: 
updated: 2025-11-24T21:41
---
# Converting Binary

Fantasy Quest needs to [migrate](https://en.wikipedia.org/wiki/Data_migration) old data from strings that _look like binary_ to the integers that the binary strings represent. For example:

- `"100" -> 4`
- `"101" -> 5`
- `"10010" -> 18`

The built-in [int()](https://docs.python.org/3/library/functions.html#int) function can convert a binary string to an integer. It takes a second argument that specifies the base of the number (binary is base 2). For example:

```py
# this is a binary string
binary_string = "100"

# convert binary string to integer
num = int(binary_string, 2)
print(num)
# 4
```

## Assignment

Complete the `binary_string_to_int` function. It takes three binary strings as input and returns each of them in the same order as integers. Each integer is the numerical value of the string when interpreted as binary.

For example:

```py
data_a, data_b, data_c = binary_string_to_int("100", "101", "110")
print(data_a)
# 4
print(data_b)
# 5
print(data_c)
# 6
```

Boots

Spellbook

Community

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Need help?** I, Boots the Efficient Bubble Sorter, can assist _without penalty_!

- main.py

- main_test.py

1

2

3

def binary_string_to_int(num_servers, num_players, num_admins):

return int(num_servers, 2), int(num_players, 2), int(num_admins, 2)

  

Submit

Run

Solution