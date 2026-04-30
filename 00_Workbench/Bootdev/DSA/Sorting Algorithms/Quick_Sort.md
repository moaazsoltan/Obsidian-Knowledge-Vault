---
tags:
aliases: 48cff49a-5048-442f-8c93-0cdda30ce1f9
created: 2025-09-29 18:08:40
modified: 2026-01-15 14:42:33
visit-later: true
parent:
---
# `= this.file.name`


> [!QUOTE] Funky bit
> Essentially we comparing J and the pivot but actually swaping g i and j

> Can be more performant as it sorts a list in place while still being a divide and conquer algorithm. Contentiously picking the smallest number can lead  to $O(n^2)$ performance. If the list is already sorted it mimics bubble sort.

Quick sort is an efficient sorting algorithm that's widely used in production sorting implementations. Like merge sort, quick sort is a recursive [divide and conquer algorithm.](https://en.wikipedia.org/wiki/Divide-and-conquer_algorithm)

**Divide**:

- Select a pivot element that will _preferably_ end up close to the center of the sorted pack
- Move everything onto the "greater than" or "less than" side of the pivot
- The pivot is now in its final position
- Recursively repeat the operation on both sides of the pivot

**Conquer**:

- The array is sorted after all elements have been through the pivot operation

## Explainer Video

## Click to hide video

## Pseudocode

- Select a "pivot" element - We'll arbitrarily choose the last element in the list
- Move through all the elements in the list and swap them around until all the numbers less than the pivot are on the left, and the numbers greater than the pivot are on the right
- Move the pivot between the two sections where it belongs
- Recursively repeat for both sections

## Assignment

We now have two sorting algorithms on our LockedIn backend! It is a bit annoying to maintain both in the codebase. Quicksort is fast on large datasets just like merge sort, but is also lighter on memory usage. Let's use quick sort for both follower count and influencer revenue sorting!

Complete the `quick_sort` and `partition` functions according to the given algorithms.

The process is started with `quick_sort(A, 0, len(A)-1)`.

`quick_sort(nums, low, high)`:

1. If `low` is less than `high`:
    1. Partition the input list using the `partition` function and store the returned "middle" index
    2. Recursively call `quick_sort` on the left side of the partition
    3. Recursively call `quick_sort` on the right side of the partition

`partition(nums, low, high)`:

1. Set `pivot` to the element at index `high`
2. Set `i` to the index _before_ `low`
3. For each index (`j`) from `low` to `high`:
    1. If the element at index `j` is less than the `pivot`:
        1. Increment `i` by `1`
        2. Swap the element at index `i` with the element at index `j`
4. Swap the element to the right of `i` with the pivot element
5. Return the new index of the pivot element (the item in the "middle" of the partition)


```python
def quick_sort(nums, low, high):
    if low < high:
        middle = partition(nums, low, high)
        quick_sort(nums, low, middle-1)
        quick_sort(nums, middle+1, high)


def partition(nums, low, high):
    pivot = nums[high]
    i = low - 1
    for j in range(low,high):
        if nums[j] < pivot:
            i += 1
            nums[i], nums[j] = nums[j], nums[i]
    nums[i+1], nums[high] = nums[high], nums[i+1]
    return i + 1

```



## Quick Sort Big O

On average, quicksort has a Big O of `O(n*log(n))`. In the worst case, and assuming we don't take any steps to protect ourselves, it can degrade to `O(n^2)`. `partition()` has a single for-loop that ranges from the lowest index to the highest index in the array. By itself, the `partition()` function is `O(n)`. The overall complexity of quicksort is dependent on _how many times_ `partition()` is called.

**Worst case**: The input is already sorted. An already sorted array results in the pivot being the largest or smallest element in the partition each time, meaning `partition()` is called a total of `n` times.

**Best case**: The pivot is the middle element of each sublist which results in `log(n)` calls to `partition()`.

### Reference

```python
def quick_sort(nums, low, high):
    if low < high:
        p = partition(nums, low, high)
        quick_sort(nums, low, p - 1)
        quick_sort(nums, p + 1, high)


def partition(nums, low, high):
    pivot = nums[high]
    i = low
    for j in range(low, high):
        if nums[j] < pivot:
            nums[i], nums[j] = nums[j], nums[i]
            i += 1
    nums[i], nums[high] = nums[high], nums[i]
    return i
```

## Fixing Quick Sort

While the version of quicksort that we implemented is almost always able to perform at speeds of `O(n*log(n))`, its Big O is still technically `O(n^2)` due to the worst-case scenario. We can fix this by altering the algorithm slightly.

Two of the approaches are:

- Shuffle input randomly before sorting. This can trivially be done in `O(n)` time.
- Actively find the median of a sample of data from the partition, this can be done in `O(1)` time.

### Random Approach

The random approach is easier to code, which is nice if you're the one writing the code.

The function simply shuffles the list into random order before sorting it, which is an `O(n)` operation. The likelihood of shuffling a large list into sorted order is so low that it's not worth considering.

### Median Approach

Another popular solution is to use the "median of three" approach. Three elements (for example: the first, middle, and last elements) of each partition are chosen and the median is found between them. That item is then used as the pivot.

This approach has less overhead, and also doesn't require randomness to be injected into the function, meaning it can remain deterministic and _pure_.


## Why Use Quick Sort?

Pros:

- **Very fast**: At least it is in the average case
- **In-Place**: Saves on memory, doesn't need to do a lot of copying and allocating

Cons:

- **Typically unstable**: changes the relative order of elements with equal keys
- **Recursive**: can incur a performance penalty in some implementations
- **Pivot sensitivity**: if the pivot is poorly chosen, it can lead to poor performance

All this said, quicksort is widely used in the real world because the trade-offs are often worth it. For example, it's a [default in PostgreSQL](https://airbyte.com/blog/postgresql-query-plans-for-sorting-data#:~:text=few%20different%20algorithms.-,Quicksort,-This%20is%20the), a popular open-source database.

I'd also like to shoutout [Timsort](https://en.wikipedia.org/wiki/Timsort), a hybrid of merge sort and insertion sort that was Python’s default from version 2.3 to 3.10. As of Python 3.11, it’s been replaced by Powersort, which makes _small but meaningful_ improvements.