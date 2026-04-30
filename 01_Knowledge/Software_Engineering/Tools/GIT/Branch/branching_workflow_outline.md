---
aliases: 14c563f8-9116-429c-871c-2c44de0886ba
modified: 2026-02-17 11:14:45
---
#### process outline
```bash
git branch test_branch 
git checkout test_branch 
git push -u origin test_branch 
git commit -am "finihes feature" 
git checkout main 
git merge test_branch 
git push origin main

// I have no idea about ths functionality here
git checkout test_branch 
git remote -v 
git branch
```
#### delete branch when done
```bash
git branch -d test_branch
```



