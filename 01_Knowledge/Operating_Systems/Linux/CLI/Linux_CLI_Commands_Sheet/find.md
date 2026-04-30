---
aliases: 63adc3ac-c843-47b3-8fb8-f2de418d8cd7
modified: 2026-02-09 20:57:58
---
# Find

The `find` command is a powerful tool for finding files and directories by name, not by their contents.

## Find a File by Name

Let's say you're looking for a file named `hello.txt` somewhere in your home directory. You can use the `find` command to search for exactly that title:

```bash
find some_directory -name hello.txt
```
## Pattern Search

The `find` command can also search for files that match a pattern. For example, if you wanted to find all files that end in `.txt`, you could run:

```bash
find some_directory -name "*.txt"
```

The `*` character is a wildcard that matches anything. If you're trying to find filenames that _contain_ a specific word, you can use the `*` character to match the rest of the filename:

```bash
# Find all filenames that contain the word "chad"
find some_directory -name "*chad*"
```


## Assignment example
adam@Home-PC:~/worldbanc/public/products$ find . -name "*join*"
./accounts/jointchecking.txt
./accounts/jointsavings.txt
./loans/jointloanshark.txt
./credit_cards/jointrewardsplux.txt