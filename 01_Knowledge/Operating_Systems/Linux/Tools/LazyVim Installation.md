---
aliases: 88f34205-1767-46db-a0a6-ef3b237c406c
modified: 2026-02-09 20:57:50
---
sudo apt update
sudo apt install neovim
nvim --version  # Should now show v0.9.5

rm -rf ~/.config/nvim  # Clear old config (if any)
git clone https://github.com/LazyVim/starter ~/.config/nvim
nvim  # Let plugins auto-install

mv ~/.config/nvim ~/.config/nvim.bak  # Optional but recommended

git clone https://github.com/LazyVim/starter ~/.config/nvim

nvim



___
### **Permanent Fixes**

#### **1. Force Proper Load Order (Recommended)**

Add this to `~/.config/nvim/lua/config/lazy.lua` (create if missing):

lua

Copy

Download

```bash
return {
  defaults = { lazy = true },
  performance = {
    rtp = {
      disabled_plugins = { "tohtml", "gzip", "zipPlugin", "netrwPlugin", "tarPlugin" },
    },
  },
  -- Ensure mason loads before lspconfig
  priority = {
    "mason.nvim",
    "mason-lspconfig.nvim",
    "nvim-lspconfig",
  },
}
```
