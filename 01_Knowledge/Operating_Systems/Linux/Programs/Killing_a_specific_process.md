---
tags:
  - linux
aliases: f8c10361-09f0-4e6b-a5fc-5022fbbc3ea8
date: 2025-06-25
visit-later:
modified: 2026-02-09 20:58:01
---
You can do this cleanly using a combination of `ps`, `grep`, and `kill`. Here's how it works:

---

### 🔍 Step 1: List all running processes

```bash
ps aux
```

This shows:

- user (`a`)
    
- processes not attached to terminal (`x`)
    
- detailed info (`u`)
    

---

### 🔍 Step 2: Filter for your target program

```bash
ps aux | grep your_program_name
```

Example:

```bash
ps aux | grep firefox
```

This will show lines like:

```
adam       4302  3.2  2.1 987654 54321 ? Sl   10:00   0:01 /usr/lib/firefox/firefox
```

---

### 💀 Step 3: Kill the process by PID

You can kill a specific PID (2nd column):

```bash
kill 4302
```

If it doesn’t die:

```bash
kill -9 4302
```

---

### 🧠 Bonus: One-liner to kill all matching

```bash
pkill -f your_program_name
```

Or if you prefer `grep` and want to kill all matches:

```bash
ps aux | grep your_program_name | grep -v grep | awk '{print $2}' | xargs kill
```

If it’s being stubborn:

```bash
ps aux | grep your_program_name | grep -v grep | awk '{print $2}' | xargs kill -9
```

---

Let me know if you want a `watch` version to monitor live, or if you're looking for something more interactive like `htop`.