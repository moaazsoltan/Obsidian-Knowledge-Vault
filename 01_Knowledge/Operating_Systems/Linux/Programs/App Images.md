---
aliases: c60238e5-515e-4736-8ca3-a73e8052ec0d
modified: 2026-02-09 20:57:49
---
```bash
cd ~/Downloads
chmod +x Todoist*.AppImage  # Makes it executable

# Run App
./Todoist*.AppImage

# Move App to Permenant Location
mkdir -p ~/Applications
mv Todoist*.AppImage ~/Applications/

# Run it
~/Applications/Todoist*.AppImage
```
### **Making It Easier to Launch (Optional)**

#### **A. Create a Desktop Shortcut**

1. Right-click on your desktop → **Create a new launcher**.
    
2. Set:
    - **Name**: `Todoist`
    - **Command**: `/home/yourusername/Applications/Todoist.AppImage`
    - (Replace `yourusername` with your actual username.)
#### **B. Add to Application Menu**
1. Open **Menu Editor** (install if missing):
```bash
sudo apt install alacarte -y
alacarte```

2. Click **New Item** → Fill in:
    - **Name**: `Todoist`
    - **Command**: Browse to your `.AppImage` file.