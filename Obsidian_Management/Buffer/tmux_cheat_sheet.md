---
tags: 
aliases: 0e61db60-6137-4a03-9f28-91668641102b
created: 2025-07-18 21:11:12
modified: 2025-07-18 21:11:12
visit-later: true
updated: 2025-11-24T21:41
---
# `= this.file.name`
# 🧪 Tmux Cheat Sheet

> A practical guide to mastering `tmux` — a terminal multiplexer for managing multiple terminal sessions.

---

## 🚀 Starting and Managing Sessions

| Action                | Command                            |
|-----------------------|-------------------------------------|
| Start tmux            | `tmux`                              |
| New named session     | `tmux new -s mysession`             |
| Detach from session   | `Ctrl + b`, then `d`                |
| List sessions         | `tmux ls`                           |
| Attach to session     | `tmux attach -t mysession`          |
| Kill session          | `tmux kill-session -t mysession`    |

---

## 🪟 Windows

| Action                    | Shortcut             |
| ------------------------- | -------------------- |
| New window                | `Ctrl + b`, then `c` |
| Switch to next window     | `Ctrl + b`, then `n` |
| Switch to previous window | `Ctrl + b`, then `p` |
| Rename current window     | `Ctrl + b`, then `,` |
| List all windows          | `Ctrl + b`, then `w` |


---

## 🧱 Panes

| Action                         | Shortcut                     |
|--------------------------------|------------------------------|
| Split pane vertically (`|`)   | `Ctrl + b`, then `%`         |
| Split pane horizontally (`—`) | `Ctrl + b`, then `"`         |
| Move between panes            | `Ctrl + b`, then arrow keys  |
| Resize pane                   | `Ctrl + b`, then `Ctrl + arrow` |
| Close pane                    | `exit` or `Ctrl + d`         |

---

## 🛠 Session Management Tips

- To keep a tmux session running after disconnecting:
  - Detach with `Ctrl + b`, `d`
  - Reconnect later with: `tmux attach -t mysession`
  
- Start a preconfigured session:
  ```bash
  tmux new-session -s mysession \; split-window -h \; split-window -v
