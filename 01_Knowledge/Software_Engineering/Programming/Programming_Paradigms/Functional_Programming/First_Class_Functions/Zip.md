---
tags:
aliases: bf27a37e-8b3e-42c7-9877-ee941571787b
created: 2025-07-30 08:16:14
modified: 2025-07-30 08:16:14
visit-later: true
parent:
---
# `= this.file.name`
# Zip

The [zip](https://docs.python.org/3/library/functions.html#zip) function takes two iterables (in this case lists), and returns a _new_ iterable where each element is a tuple containing one element from each of the original iterables.

```py
a = [1, 2, 3]
b = [4, 5, 6]

c = list(zip(a, b))
print(c)
# [(1, 4), (2, 5), (3, 6)]
```

## Assignment

Complete the `pair_document_with_format` function. It takes two lists of strings as input:

- `doc_names`: the names of documents
- `doc_formats`: the file formats of the documents

1. [ ] `zip` up the lists into a single list of tuples with the names as the first index and the formats as the second index in each tuple.
2. [ ] [filter](https://docs.python.org/3/library/functions.html#filter) the list of tuples to only include tuples where the format is one of the given `valid_formats`.

Return the result **as a list**.