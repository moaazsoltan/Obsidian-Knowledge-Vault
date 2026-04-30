---
aliases: 162dd962-935f-4e2f-89df-81124c6e6b3f
modified: 2026-02-17 11:15:07
---

| Name         | `=this.file.name`     |
| ------------ | --------------------- |
| **Created**  | `=this.file.ctime`    |
| **Modified** | `=this.file.mtime`    |
| **Parent**   | `=this.file.inlinks`  |
| **Children** | `=this.file.outlinks` |
[Reference](https://stackoverflow.com/questions/11536764/how-to-fix-attempted-relative-import-in-non-package-even-with-init-py)
```python
if __name__ == '__main__':
    if __package__ is None:
        import sys
        from os import path
        sys.path.append( path.dirname( path.dirname( path.abspath(__file__) ) ) )
        from components.core import GameLoopEvents
    else:
        from ..components.core import GameLoopEvents
```

^36128d

