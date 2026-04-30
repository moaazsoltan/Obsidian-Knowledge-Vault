---
aliases: e39d0a35-808f-4b33-8ef9-f5e3bcf737c7
modified: 2026-02-04 17:25:14
---
Have init.py within every testing directory and every pacakge as necessary. If pacakges aren’t importing have conftest.py in the testing direcotry and / or use py -m pytest isntead of pytest. Works and idk why
## Folder Structures
![[01_Knowledge/Software_Engineering/Programming_Languages/Python/Pytest/attachments/Pasted image 20250303181508.png|500]]
## Making Pytest have a fixed parent directory
```bash
PYTHONPATH=$(pwd) pytest
```
