---
tags:
aliases: 6f3c5768-a441-499f-abe1-a5ddc1f09a79
created: 2025-09-29 13:58:20
modified: 2026-02-09 20:56:50
visit-later: true
parent:
---
# `= this.file.name`
> While generally being slow it is quite fast for an almost ore-sorted set.

Insertion sort builds a sorted list one item at a time. It's much less efficient on large lists than merge sort because it's `O(n^2)`, but it's actually faster (not in Big O terms, but due to smaller constants) than merge sort on small lists.

## Insertion Sort Big O

Insertion sort has a Big O of `O(n^2)`, because that is its _worst case_ complexity.

The outer loop of insertion sort always executes `n` times, while the inner loop depends on the input.

- **Best case**: If the data is pre-sorted, insertion sort becomes really fast. Can you see why?
- **Average case**: The average case is `O(n^2)` because the inner loop will execute about half of the time.
- **Worst case**: If the data is in reverse order, it's still `O(n^2)` and the inner loop will execute every time.

## Why Use Insertion Sort?

- **Fast**: for very small data sets (even faster than merge sort and quick sort, which we'll cover later)
- **Adaptive**: Faster for partially sorted data sets
- **Stable**: Does not change the relative order of elements with equal keys
- **In-Place**: Only requires a constant amount of memory
- **Inline**: Can sort a list as it receives it

## Why Is Insertion Sort Fast for Small Lists?

Many production sorting implementations use insertion sort for very small inputs under a certain threshold (very small, like `10`-ish), and switch to something like quicksort for larger inputs. They use insertion sort because:

- There is no recursion overhead
- It has a tiny memory footprint
- It's a stable sort as described above

## Reference

```python
def insertion_sort(nums):
    for i in range(len(nums)):
        j = i
        while j > 0 and nums[j - 1] > nums[j]:
            nums[j], nums[j - 1] = nums[j - 1], nums[j]
            j -= 1
    return nums
```

Bo
## Assignment

Our influencers want to sort their affiliate deals by revenue. None of our users have more than a couple hundred affiliate deals, so we don't **need** an `n * log(n)` algorithm like merge sort. In fact, `insertion_sort` can be faster than `merge_sort`, and uses less of our server's memory.

Complete the `insertion_sort` function according to the given pseudocode:

1. For each index in the input list, starting with the second element:
    1. Set a `j` variable to the current index
    2. While `j` is greater than `0` and the element at index `j-1` is greater than the element at index `j`:
        1. Swap the elements at indices `j` and `j-1`
        2. Decrement `j` by `1`
2. Return the list

## Tip

In some languages you need to use a `temp` variable to swap values, but in python you can do that in a single line:

```python
a = 5
b = 3
a, b = b, a
print(a)
# 3
print(b)
# 5
```

## Implementation
```python
def insertion_sort(nums):
    i = 1
    j = 1

    for index in range(0, len(nums)):
        j = index
        while j > 0 and nums[j-1] > nums[j]:
            nums[j], nums[j-1] = nums[j-1], nums[j]
            j -= 1

    return nums
```

```python
def insertion_sort(nums):
    for i in range(len(nums)):
        j = i
        while j > 0 and nums[j - 1] > nums[j]:
            nums[j], nums[j - 1] = nums[j - 1], nums[j]
            j -= 1
    return nums
```