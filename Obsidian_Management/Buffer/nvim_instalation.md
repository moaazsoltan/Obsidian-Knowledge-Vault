---
tags: 
aliases: 87cf6037-52a3-4c5a-a0fe-24e06d95b669
date: 2025-06-25
visit-later: 
created: 2025-08-05T21:17
updated: 2025-11-24T21:41
---
Installing Neovim and LazyVim on your homelab involves a few steps. Below is a comprehensive guide to get you started:

---

### **1. Install Neovim**
First, ensure Neovim (v0.9.0 or later) is installed on your homelab machine.

#### **On Ubuntu/Debian:**
```bash
sudo apt update
sudo apt install -y software-properties-common
sudo add-apt-repository -y ppa:neovim-ppa/unstable
sudo apt update
sudo apt install -y neovim
```

#### **On Arch Linux:**
```bash
sudo pacman -S neovim
```

#### **On Fedora:**
```bash
sudo dnf install -y neovim
```

#### **From Source (if needed):**
```bash
git clone https://github.com/neovim/neovim
cd neovim
make CMAKE_BUILD_TYPE=Release
sudo make install
```

Verify the installation:
```bash
nvim --version
```

---

### **2. Install LazyVim**
LazyVim is a Neovim configuration that uses `lazy.nvim` as its plugin manager.

#### **Option 1: Fresh Install (Recommended)**
1. **Backup your existing Neovim config (if any):**
   ```bash
   mv ~/.config/nvim ~/.config/nvim.bak
   mv ~/.local/share/nvim ~/.local/share/nvim.bak
   mv ~/.local/state/nvim ~/.local/state/nvim.bak
   mv ~/.cache/nvim ~/.cache/nvim.bak
   ```

2. **Clone LazyVim starter:**
   ```bash
   git clone https://github.com/LazyVim/starter ~/.config/nvim
   ```

3. **Remove the `.git` folder (optional, to treat it as your own config):**
   ```bash
   rm -rf ~/.config/nvim/.git
   ```

4. **Start Neovim:**
   ```bash
   nvim
   ```
   - LazyVim will auto-install plugins on first launch.

---

#### **Option 2: Migrate Existing Config**
If you already have a Neovim config and want to integrate LazyVim:
1. Install `lazy.nvim` in your config:
   ```lua
   -- ~/.config/nvim/lua/plugins.lua
   return {
     {
       "folke/lazy.nvim",
       -- other plugins...
     }
   }
   ```
2. Follow [LazyVim's docs](https://www.lazyvim.org/) for migration.

---

### **3. Post-Installation Setup**
- **Install Dependencies:**
  - For LazyVim to work well, ensure you have:
    - `git` (for plugin management)
    - A **Nerd Font** (for icons, e.g., [FiraCode Nerd Font](https://www.nerdfonts.com/))
    - `ripgrep` (for telescope search):
      ```bash
      sudo apt install ripgrep  # Ubuntu/Debian
      sudo pacman -S ripgrep    # Arch
      sudo dnf install ripgrep  # Fedora
      ```

- **Customize LazyVim:**
  - Edit config files in `~/.config/nvim/lua/config/`.
  - Add/remove plugins in `~/.config/nvim/lua/plugins/`.

---

### **4. Remote Access (Optional)**
If your homelab is headless and you want to access Neovim remotely:
- **Via SSH:**
  ```bash
  ssh user@homelab-ip -t 'nvim'
  ```
- **Or use VS Code with SSH extension + Neovim integration.**

---

### **5. Update LazyVim**
To update plugins later:
1. Open Neovim.
2. Run `:Lazy update`.

---

### **Troubleshooting**
- If plugins fail to install, check `:Lazy log`.
- Ensure `nodejs` (for LSP) is installed:
  ```bash
  curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
  sudo apt install -y nodejs
  ```

---

That’s it! You now have Neovim with LazyVim running on your homelab. Let me know if you need help with specific configurations. 🚀