---
tags:
aliases: 1bbbe2b5-08bc-45c4-8ed9-e352e4eaf51e
created: 2025-09-19 15:10:12
modified: 2026-02-09 14:21:12
visit-later: true
parent:
---
# `= this.file.name`
# Merge Sort

Merge sort is a [recursive](https://en.wikipedia.org/wiki/Recursion) sorting algorithm and it's quite a bit faster than bubble sort. It's a [divide and conquer algorithm.](https://en.wikipedia.org/wiki/Divide-and-conquer_algorithm):

- **Divide**: divide the large problem into smaller problems, and recursively solve the smaller problems
- **Conquer**: Combine the results of the smaller problems to solve the large problem

In merge sort we:

- Divide the array into two (equal) halves (divide)
- Recursively sort the two halves
- Merge the two halves to form a sorted array (conquer)

## Algorithm

The algorithm consists of two separate functions, `merge_sort()` and `merge()`.

`merge_sort()` divides the input array into two halves, calls itself on each half, and then merges the two sorted halves back together in order.

The `merge()` function merges two already sorted lists back into a single sorted list. At the lowest level of recursion, the two "sorted" lists will each only have one element. Those single element lists will be merged into a sorted list of length two, and we can build from there.

_In other words, all the "real" sorting happens in the `merge()` function._

### merge_sort() pseudocode

Input: `A`, an unsorted list of integers

1. If the length of `A` is less than `2`, it's already sorted so return it
2. Split the input array into two halves down the middle
3. Call `merge_sort()` twice, once on each half
4. Return the result of calling merge(`sorted_left_side`, `sorted_right_side`) on the results of the `merge_sort()` calls

### merge() pseudocode

Inputs: `A` and `B`. Two sorted lists of integers

1. Create a new `final` list of integers.
2. Set `i` and `j` equal to zero. They will be used to keep track of indexes in the input lists (`A` and `B`).
3. Use a loop to compare the current elements of `A` and `B`. If an element in `A` is less than or equal to its respective element in `B`, add it to the final list and increment `i`. Otherwise, add the item in `B` to the final list and increment `j`. Continue until all items from one of the lists have been added.
4. After comparing all the items, there may be some items left over in either `A` or `B`. Add those extra items to the final list.
5. Return the final list.


# Why Merge Sort?

Pros:

- **Fast**: Merge sort is much faster than bubble sort. `O(n*log(n))` instead of `O(n^2)`.
- **Stable**: Merge sort is a [stable sort](https://en.wikipedia.org/wiki/Category:Stable_sorts) which means that values with duplicate keys in the original list will be in the same order in the sorted list.

Cons:

- **Memory usage**: Most sorting algorithms can be performed using a single copy of the original array. Merge sort requires extra subarrays in memory.
- **Recursive**: Merge sort requires many recursive function calls, and in many languages (like Python), this can incur a performance penalty.
## Assignment

Our LockedIn influencers are complaining that when they sort their followers by follower count, it gets really slow if they have more than `1,000` followers (because we're using Bubble Sort). Let's speed it up for them with merge sort.

Complete the `merge_sort` and `merge` functions according to the described algorithms.


```python
def merge_sort(nums):
    if len(nums) < 2:
        return nums
    mid = len(nums)//2
    right_arr = nums[len(nums)//2:]
    left_arr = nums[:len(nums)//2]

    return merge(merge_sort(left_arr), merge_sort(right_arr))


def merge(first, second):
    final = []
    i, j = 0, 0
    
    while i < len(first) and j < len(second):
        first_value = first[i]
        second_value = second[j]

        if first_value <= second_value:
            final.append(first_value)
            i+= 1
        elif first_value > second_value:
            final.append(second_value)
            j+=1
            
    # add left over items
    if i < len(first):
        final.extend(first[i:])
    if j < len(second):
        final.extend(second[j:])

    return final

```

```python
def merge_sort(nums):
    if len(nums) < 2:
        return nums
    first = merge_sort(nums[: len(nums) // 2])
    second = merge_sort(nums[len(nums) // 2 :])
    return merge(first, second)


def merge(first, second):
    final = []
    i = 0
    j = 0
    while i < len(first) and j < len(second):
        if first[i] <= second[j]:
            final.append(first[i])
            i += 1
        else:
            final.append(second[j])
            j += 1
    while i < len(first):
        final.append(first[i])
        i += 1
    while j < len(second):
        final.append(second[j])
        j += 1
    return final
```

![[Obsidian_Management/attachments/Pasted image 20250929034555.png|750]]