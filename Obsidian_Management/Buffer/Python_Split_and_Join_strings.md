---
tags:
  - python
  - string_manipulation
aliases: 16fc1675-3e02-47fa-943d-9ce278aa7aa6
created: 2025-07-08 23:40:45
modified: 2025-07-08 23:40:45
visit-later: true
updated: 2025-11-24T21:41
---
# `= this.file.name`
# Split a String Into a List of Words

The `.split()` method in Python is called on a string and returns a list by splitting the string based on a given delimiter. If no delimiter is provided, it will split the string on whitespace. Here's a quick example:

```python
message = "hello there sam"
words = message.split()
print(words)
# Prints: ["hello", "there", "sam"]
```

## Join a List of Strings Into a Single String

The `.join()` method is called on a delimiter (what goes between all the words in the list), and takes a list of strings as input.

```python
list_of_words = ["hello", "there", "sam"]
sentence = " ".join(list_of_words)
print(sentence)
# Prints: "hello there sam"
```

