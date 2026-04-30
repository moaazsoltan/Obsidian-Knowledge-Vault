---
tags: 
aliases: 4efc24e4-a4dc-4c34-85d4-88670e2244b5
created: 2025-07-08 02:32:27
modified: 2025-07-08 02:32:27
visit-later: true
updated: 2025-11-24T21:41
---
# `= this.file.name`

Python has a built-in keyword [del](https://docs.python.org/3/tutorial/datastructures.html#the-del-statement) that deletes items from objects. In the case of a list, you can delete specific indexes or entire slices.

```python
nums = [1, 2, 3, 4, 5, 6, 7, 8, 9]

# delete the fourth item
del nums[3]
print(nums)
# Output: [1, 2, 3, 5, 6, 7, 8, 9]

# delete the second item up to (but not including) the fourth item
nums = [1, 2, 3, 4, 5, 6, 7, 8, 9]
del nums[1:3]
print(nums)
# Output: [1, 4, 5, 6, 7, 8, 9]

# delete all elements
nums = [1, 2, 3, 4, 5, 6, 7, 8, 9]
del nums[:]
print(nums)
# Output: []
```

## Assignment

In Fantasy Quest there is a list of strongholds on the map that players can visit to defeat powerful bosses. Let's update the `trim_strongholds` function to:

1. [ ] Delete the first stronghold from the list
2. [ ] Delete the last two strongholds from the list

Boots

Spellbook

Community

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Need help?** I, Boots the Master of Code and Casting, can assist... _for a price_.

- main.py

- main_test.py

1

2

3

4

def trim_strongholds(strongholds):

del strongholds[0]

del strongholds[]

  

d

Submit

Run

Solution