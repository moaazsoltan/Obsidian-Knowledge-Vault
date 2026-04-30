---
tags:
aliases:
created: 2026-04-06 10:34:50
modified: 2026-04-06 10:34:50
visit-later: true
parent:
uid:
---
In the context of database management systems, a **miss** (specifically a **buffer cache miss**) occurs when the database engine looks for a specific piece of data in its high-speed memory but finds that it isn't there.

To understand this, it helps to look at the hierarchy of how databases store and access information.

### The Memory Hierarchy

Databases don't usually pull data directly from the disk for every single query because disks are significantly slower than RAM. Instead, they use a **Buffer Cache** (or Buffer Pool)—a reserved area of main memory (RAM) that stores copies of data recently read from the disk.

---

### Hit vs. Miss

When a thread needs to process a row or a page, it first checks the cache:

- **Cache Hit:** The data is already in the RAM. The thread accesses it almost instantaneously.
    
- **Cache Miss:** The data is **not** in the RAM. This triggers the "synchronous operation" you mentioned.
    

### Why a "Miss" Causes a Stall

Think of it like cooking:

- **A Hit** is having the salt right there on the counter. You don't stop moving.
    
- **A Miss** is realizing you’re out of salt. You have to stop cooking, drive to the store (the disk), wait in line, and come back.
    

In technical terms, the CPU is thousands of times faster than a standard disk. While the disk is spinning or the flash memory is being accessed to fetch that missing page, the thread has nothing to do. Instead of wasting CPU cycles waiting, the operating system performs a **context switch**, putting that thread to sleep and swapping in a different task to keep the processor busy.

### The Impact

A high rate of misses is generally the primary bottleneck for database performance. This is why database administrators focus heavily on the **Buffer Cache Hit Ratio**, calculated as:

$$\text{Hit Ratio} = \frac{\text{Total Requests} - \text{Cache Misses}}{\text{Total Requests}} \times 100$$

> **Note:** While "overlapping" (asynchrony) is the goal, the reading thread is fundamentally blocked because it cannot perform logic on data it doesn't physically have yet.