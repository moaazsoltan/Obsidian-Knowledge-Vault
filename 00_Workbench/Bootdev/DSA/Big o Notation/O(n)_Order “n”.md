---
tags:
aliases: d30c8d07-9a19-41cc-a6d1-176112983a00
created: 2025-09-16 15:35:26
modified: 2025-09-16 15:35:26
visit-later: true
parent:
---
# `= this.file.name`
# O(n) - Order “n”

`O(n)` is _very_ common - When the number of steps in an algorithm grows at the same rate as its input size, it's classified as `O(n)`

For example, our `find min` algorithm from earlier is `O(n)`:

1. Set `min` to positive infinity.
2. For each number in the list, compare it to `min`. If it is smaller, set `min` to that number.
3. `min` is now set to the smallest number in the list.

The input to the `find min` algorithm is a list of size `n`. Because we loop over each item in the input once, we add one step to our algorithm for each item in our list.

As we use `find min` with larger and larger inputs, the length of time it takes to execute the function grows at a steady linear pace. We can reasonably estimate the time it will take to run, based on a previous measurement. If we find that:

|Input size|Time to run|
|---|---|
|`find_min(10 items)`|2 ms|

Then we can estimate the following:

|Input size|Time to run|
|---|---|
|`find_min(100 items)`|20 ms|
|`find_min(1000 items)`|200 ms|
|`find_min(10000 items)`|2000 ms|

## Assignment

LockedIn users want to know which of their followers has the _highest_ engagement score.

Complete the `find_max` function. It should take a list of integers and return the largest value in the list.

The "runtime complexity" (aka Big O) of this function should be `O(n)`.

Don't exclude negative values from the result.

Boots

Spellbook

Community

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Need help?** I, Boots the Lover of Salmon, can assist _without penalty_!

- main.py

- main_test.py

1

2

3

4

5

6

7

8

def find_max(nums):

max = float("-inf")

  

for i in nums:

if i > max:

max = i

return max

  

Submit

Run

Solution

![success notification](https://www.boot.dev/_nuxt/crown.Vorv3HHR.png)

You've joined the Quartz Tiger League!

×