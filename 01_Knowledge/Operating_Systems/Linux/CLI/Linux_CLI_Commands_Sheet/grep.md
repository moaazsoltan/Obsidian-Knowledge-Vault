---
aliases: a7700e50-4ede-4576-af9f-7184663b199e
modified: 2026-02-09 20:57:52
---
The [grep command](https://www.digitalocean.com/community/tutorials/grep-command-in-linux-unix) allows you to search for text in files. It has a _ton_ of capability, and we'll only be scratching the surface of its true power.:
```bash
grep "hello" words.txt
```
The most basic use for `grep` is to search for a string in a file. For example, if we wanted to search for the word "hello" in the file `words.txt`, we could run:
# grep Multiple Files

You can also search multiple files at once. For example, if we wanted to search for the word "hello" in `hello.txt` and `hello2.txt`, we could run:

```bash
grep "hello" hello.txt hello2.txt
```

## Recursive Search

You can also search an entire directory, including all subdirectories. For example, to search for the word "hello" in the current directory and all subdirectories:

```bash
grep -r "hello" .
```

_The `.` is a special alias for the current directory._
