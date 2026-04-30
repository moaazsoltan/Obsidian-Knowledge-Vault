---
tags:
aliases: 436862d7-600d-4971-930b-7f12c45d7a56
created: 2025-09-16 12:00:26
modified: 2025-09-16 12:00:26
visit-later: true
parent:
---
# `= this.file.name`
# Big O Notation

There are _a lot_ of existing algorithms; some are fast and some are slow. Some use lots of memory. It can be hard to decide which algorithm is the best to solve a particular problem.

["Big O"](https://en.wikipedia.org/wiki/Big_O_notation) analysis (pronounced "Big Oh", not "Big Zero") is one way to compare the practicality of algorithms by classifying their [time complexity](https://en.wikipedia.org/wiki/Time_complexity).

> Big O is a characterization of algorithms according to their worst-case growth rates

We write Big-O notation like this:

```
O(formula)
```

Where `formula` describes how an algorithm's run time or space requirements grow **as the input size grows.**

- `O(1)` - constant
- `O(log n)` - logarithmic
- `O(n)` - linear
- `O(n^2)` - squared
- `O(2^n)` - exponential
- `O(n!)` - factorial

The following chart shows the growth rate of several different Big O categories. The size of the input is shown on the `x axis` and how long the algorithm will take to complete is shown on the `y axis`.

![](https://cdn-media-1.freecodecamp.org/images/1*KfZYFUT2OKfjekJlCeYvuQ.jpeg)

[-- source](https://www.bigocheatsheet.com/)

As the size of inputs grows, the algorithms become slower to complete (take longer to run). The _rate_ at which they become slower is defined by their Big O category.

For example, `O(n)` algorithms slow down more slowly than `O(n^2)` algorithms.

## The Worst Big-O Category?

The algorithms that slow down the fastest in our chart are the factorial and exponential algorithms, or `O(n!),` and `O(2^n)`.