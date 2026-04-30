---
tags:
aliases:
created: 2026-04-14 17:11:59
modified: 2026-04-14 17:13:12
visit-later: true
parent:
uid:
---
```bash
# always in this order
git add .
git commit -m "..."
git tag -a vX.X.X -m "..."
git push
git push origin vX.X.X
./deploy.sh
```