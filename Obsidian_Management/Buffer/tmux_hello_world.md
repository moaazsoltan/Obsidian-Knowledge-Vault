---
tags:
  - tmux
  - linux
  - tools
aliases: 0e49d006-ecae-463e-84e9-83daa2262ae1
date: 2025-06-25
visit-later: true
created: 2025-08-05T21:17
updated: 2025-11-24T21:41
---
Awesome. Here's how to **install and start using `tmux`**, depending on your OS:

---

### 🧰 Step 1: Install `tmux`

#### On **Debian/Ubuntu**:

```bash
sudo apt update
sudo apt install tmux
```

#### On **Arch/Manjaro**:

```bash
sudo pacman -S tmux
```

#### On **macOS** (using Homebrew):

```bash
brew install tmux
```

---

### ▶️ Step 2: Start a New Session

```bash
tmux new -s mysession
```

This opens a new tmux session named `mysession`.

---

### 💡 Basic Controls (Prefix is `Ctrl+b`)

All tmux commands start with a _prefix_ (`Ctrl+b`), then another key:

|Action|Command|
|---|---|
|Detach from session|`Ctrl+b`, then `d`|
|Split pane vertically|`Ctrl+b`, then `"`|
|Split pane horizontally|`Ctrl+b`, then `%`|
|Switch panes|`Ctrl+b`, then arrow|
|Create new window (tab)|`Ctrl+b`, then `c`|
|Switch windows|`Ctrl+b`, then `n` / `p`|
|List sessions|`tmux ls`|
|Reattach session|`tmux attach -t mysession`|
|Kill session|`tmux kill-session -t mysession`|

---

### 🧪 Try This Mini Demo:

1. Start tmux:
    
    ```bash
    tmux new -s demo
    ```
    
2. Inside tmux:
    
    - Run a command: `htop` (or `top`)
        
    - Press `Ctrl+b`, then `%` → You now have 2 panes.
        
    - In the new pane: `tail -f /var/log/syslog` (or any log file)
        
    - Press `Ctrl+b`, then `d` to detach.
        
    - Back in your regular shell:
        
        ```bash
        tmux attach -t demo
        ```
        

You're now multitasking like a pro.

---

Want me to show you how to set up a `.tmux.conf` file to customize keybindings and appearance next?