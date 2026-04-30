---
tags:
aliases:
created: 2026-02-11 21:44:48
modified: 2026-04-23 11:48:46
visit-later: true
parent:
uid:
---
https://lovable.dev
https://bolt.new/
https://v0.app/
https://replit.com/


---
If you have $N$ items and want to group them by $K$, the number of groups is always:
`(N + K - 1) / K`
___
### Comparison: Pessimistic vs. Optimistic

To truly understand pessimistic locking, it helps to see it next to its alternative:

- **Pessimistic:** "I think you’re going to break my work, so I'm locking you out now."
    
- **Optimistic:** "I'll assume nobody will touch this. I'll check at the very end if someone changed it; if they did, I'll just fail and try again."
___
Update gitignore cache
```bash
git rm -r --cached GameStore.Api/obj
git rm -r --cached GameStore.Api/bin
git commit -m "Remove tracked build artifacts"
```