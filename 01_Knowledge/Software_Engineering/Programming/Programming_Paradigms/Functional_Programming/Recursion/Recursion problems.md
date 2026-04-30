---
tags:
aliases: 969064e5-c75a-4396-9266-5b41e672519d
created: 2025-08-24 08:07:44
modified: 2026-02-17 11:16:00
visit-later: true
parent:
---
# `= this.file.name`

# Recursion Practice

In Doc2Doc, we have a search function to find the longest word in a document.

## Assignment

Complete the `find_longest_word` function without a loop. It accepts string inputs, `document`, and optional `longest_word`, which is the current longest word and defaults to an empty string.

1. [ ] Check if the first word is longer than the current `longest_word`, then recur for the rest of the document.
    - Words with equal length to `longest_word` should be skipped.
2. [ ] Ensure there are no potential [index errors](https://docs.python.org/3/library/exceptions.html#IndexError).

Assume that a "word" means a series of any consecutive non-whitespace characters. For example, `find_longest_word("How are you?")` should return the string `"you?"`.

You can use [`.split`](https://docs.python.org/3/library/stdtypes.html#str.split) with `maxsplit=1`.  
That will split a string into a list of `[first_word, rest_of_string]`

```python
def find_longest_word(document, longest_word=""):
    # base case
    if len(document) == 0:
        return longest_word
        
    # check if longest word
    try:
        word, split_document = document.split(" ", maxsplit=1)
        longest_word = return_longer_word(word, find_longest_word(split_document))
    except:
        longest_word = return_longer_word(document, longest_word)
    # recursive logic
    
    # return
    return longest_word


def return_longer_word(wrd1, wrd2):
    if len(wrd1) >= len(wrd2):
        return wrd1
    return wrd2
```

```python
def find_longest_word(document, longest_word=""):
    if len(document) == 0:
        return longest_word
    words = document.split(maxsplit=1)
    if len(words) < 1:
        return longest_word
    first_word = words[0]
    if len(first_word) > len(longest_word):
        longest_word = first_word
    if len(words) < 2:
        return longest_word
    return find_longest_word(words[1], longest_word)
```


## Recursion Practice

In Doc2Doc, we might have documents nested inside other documents, forming a kind of tree. You know how crazy `.docx` files can get...

Anyways, we want to find out how deeply nested a given document is.

## Assignment

Complete the `count_nested_levels` function.

1. [ ] Loop over `document_id`s in the `nested_documents` dictionary
    1. [ ] If the current `document_id` matches the `target_document_id`, return its `level` of nesting
    2. [ ] If the `target_document_id` is not found, recursively call `count_nested_levels` on the current `document_id` and increment the `level`
    3. [ ] If the recursive call found the `target_document_id`'s level, return it
2. [ ] If the `target_document_id` doesn't exist, the function should return `-1`

## Example

In this dictionary, the document with id `3` is nested 2 levels deep. Document `2` is nested 1 level deep.

```py
{
    1: {
        3: {}
    },
    2: {}
}
```

```python
def count_nested_levels(nested_documents, target_document_id, level=1):
    # base case: found document or last level possible for specific leaf
    if target_document_id in list(nested_documents.keys()):
        return level
        
    if not isinstance(nested_documents, dict):
        return -1
        
    # recursion
    level_items = []
    for key in list(nested_documents.keys()):
        recur_level = count_nested_levels(nested_documents[key], target_document_id, level+1)
        if recur_level != -1:
            return recur_level

    # return

    return -1



test_dict = {
    1: {
        3: {}
    },
    2: {}
}

print(test_dict[list(test_dict.keys())[0]])
```