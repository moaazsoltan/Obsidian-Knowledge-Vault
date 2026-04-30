---
tags:
  - linux
  - hard_links
aliases: 493d147a-f0dc-4fdb-b193-d1e8590329f6
date: 2025-06-25
visit-later: true
created: 2025-08-05T21:17
updated: 2025-11-24T21:41
---
Perfect — since both `/mnt/data/docker` and `/mnt/data/backups` are on the **same filesystem** (`/dev/sda2`, `ext4`), you **can** create **hard links** for the files inside.

---

## ✅ To Hard Link All Files from `/mnt/data/docker` to `/mnt/data/backups/docker`

This will replicate all files using **hard links**, so changes to either path reflect in both places.

### 🔧 Step-by-step:

1. **Create the target directory:**
    
    bash
    
    CopyEdit
    
    `mkdir -p /mnt/data/backups/docker`
    
2. **Preserve the directory structure and hard link the files:**
    
    bash
    
    CopyEdit
    
    `cd /mnt/data/docker find . -type d -exec mkdir -p /mnt/data/backups/docker/{} \; find . -type f -exec ln {} /mnt/data/backups/docker/{} \;`
    

---

## 🔎 Explanation

- `find . -type d` — finds all subdirectories and recreates them.
    
- `find . -type f` — finds all files and hard-links them into the mirrored structure.
    
- Hard links are indistinguishable from the original: they **share the same inode**.
    

---

## ✅ Confirm It Worked

You can verify the hard links with:

bash

CopyEdit

`ls -li /mnt/data/docker/some/file ls -li /mnt/data/backups/docker/some/file`

If the **inode numbers are the same**, the hard link was successful.

---

## 🚨 Notes

- Changes to the **contents** of the files will reflect in both locations.
    
- Deleting one hard link doesn't delete the file until all links are gone.
    
- This doesn't hard-link directories — just the files **within** them.
    

---

Would you like a script to automate this regularly (e.g. cron job or systemd timer)?

Ask ChatGPT