---
tags:
aliases: 9637e6f5-94be-440f-b10d-dc69e6314354
created: 2025-07-30 21:00:35
modified: 2026-02-17 11:15:38
visit-later: true
parent:
---
# `= this.file.name`

# Higher Order Functions Practice

Doc2Doc needs a way to restore documents from saved backups. However, not all original documents may have backups, and some backups might be corrupted.

## Assignment

Complete the `restore_documents` function in one line - if you can. It takes two tuples of document strings, `originals` and `backups`, as input and returns a `set`.

1. [ ] Convert all documents to the same case with `.upper()` for comparison.
2. [ ] Filter out documents that are corrupted strings of random numbers with `.isdigit()`.
3. [ ] Return the combined `originals` and `backups` tuples, removing any duplicates using a `set`.

## Tip

I used `map`, `filter` and lambda functions to complete the function on one line, but it's split up by multi-line formatting for your readability.

```python
def restore_documents(originals, backups):
    return set(filter(lambda x: not x.isdigit(), map(lambda x : x.upper(), list(originals)))) | set(filter(lambda x: not x.isdigit(), map(lambda x : x.upper(), list(backups))))
```


```python
def restore_documents(originals, backups):
    return set(
        filter(
            lambda doc: not doc.isdigit(),
            map(lambda doc: doc.upper(), originals + backups),
        )
    )
```



1

2

3

4

def restore_documents(originals, backups):

~~# return set(filter(lambda x: x.isdigit(), map(lambda x : x.upper(), list(originals))))~~

~~return set(filter(lambda x: not x.isdigit(), map(lambda x : x.upper(), list(originals)))) | set(filter(lambda x: not x.isdigit(), map(lambda x : x.upper(), list(backups))))~~

  

1

2

3

4

5

6

7

8

def restore_documents(originals, backups):

return set(

filter(

lambda doc: not doc.isdigit(),

map(lambda doc: doc.upper(), originals + backups),

)

)

  

Submit

Run

Solution