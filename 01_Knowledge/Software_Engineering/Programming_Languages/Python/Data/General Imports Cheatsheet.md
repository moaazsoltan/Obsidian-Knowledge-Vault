---
aliases: 420b2fe8-2384-4d40-a6b8-6446ce53ec39
modified: 2026-02-04 17:25:13
---

| Name         | `=this.file.name`     |
| ------------ | --------------------- |
| **Created**  | `=this.file.ctime`    |
| **Modified** | `=this.file.mtime`    |
| **Parent**   | `=this.file.inlinks`  |
| **Children** | `=this.file.outlinks` |
![[01_Knowledge/Software_Engineering/Programming_Languages/Python/Data/How to import from one local package to another#^36128d]]

![[01_Knowledge/Software_Engineering/Programming_Languages/Python/Data/Ultimate Solution to circumvent import errors#^a88390]]

##### Consistently have this code in all my modules for imports to work correctly
```python
if __name__ == "__main__":

    main()
```

##### If an import isn't working despite everything looks right check these 2 things
1. Check that you are running it from the correct directory
2. Check that the imported modules are correctly carrying out correct imports and main() functions as well