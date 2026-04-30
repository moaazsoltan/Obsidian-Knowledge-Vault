---
tags: 
aliases: 08360560-395e-4e55-b249-2b819ff55689
created: 2025-08-28 12:09:53
modified: 2025-08-28 12:09:53
visit-later: true
parent: 
updated: 2025-11-24T21:41
---
# Copy & Paste in Vim

## Copy (Yank)
- `yy` → copy (yank) the current line

## Paste
- `p` → paste below the current line  
- `P` → paste above the current line  

## Cut (Delete + Paste)
- `dd` → cut (delete) the current line  
- then use `p` or `P` to paste

## Undo in Vim

- `u` → undo last change  
- `U` → undo all changes on the current line  
- `Ctrl + r` → redo (undo the undo)  
## Closing Vim Suggestions (Completion Menu)

- `<C-e>` → close the popup menu, keep your current text  
- `<C-y>` → accept the current suggestion  
