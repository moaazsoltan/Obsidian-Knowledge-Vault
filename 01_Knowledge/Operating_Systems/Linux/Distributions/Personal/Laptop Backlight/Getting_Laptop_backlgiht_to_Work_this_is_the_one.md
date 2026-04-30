---
aliases: e652678b-6978-4cc4-9bd8-8732e5cab68d
modified: 2026-02-09 20:58:20
---
Absolutely, Adam. Here's the **precise, step-by-step reference** of everything we did to get your Monster Tulpar T5 V23.4’s keyboard backlight working on Linux Mint.

---

# ✅ How to Get Keyboard Backlight Working on Monster (Clevo) Laptop on Linux Mint

## 🧰 Requirements

- Linux Mint (based on Ubuntu)
    
- Kernel headers installed
    
- `gcc` compiler
    
- Secure Boot **disabled**
    

---

## 📦 Step 1: Install Dependencies

```bash
sudo apt update
sudo apt install -y git build-essential linux-headers-$(uname -r)
```

---

## 🧪 Step 2: Clone the Tuxedo Keyboard Driver Repo

```bash
git clone https://github.com/tuxedocomputers/tuxedo-keyboard.git
cd tuxedo-keyboard
```

---

## 🛠 Step 3: Build and Install the Kernel Modules

```bash
make clean
make
sudo make install
```

> This will compile and place the `.ko` modules under `/lib/modules/<your-kernel>/updates/`.

---

## 🔁 Step 4: Update Module Dependencies

```bash
sudo depmod -a
```

---

## 🔌 Step 5: Manually Load Required Modules

```bash
sudo modprobe clevo_acpi
sudo modprobe clevo_wmi
sudo modprobe uniwill_wmi
sudo modprobe tuxedo_io
sudo modprobe tuxedo_keyboard
```

> If Secure Boot is ON, these may fail silently or get rejected. Secure Boot must be disabled for unsigned modules to load.

---

## 💡 Step 6: Confirm LED Interface Exists

```bash
ls /sys/class/leds
```

Look for:

```
rgb:kbd_backlight
```

---

## 🌈 Step 7: Control the Keyboard Backlight

### Check max brightness:

```bash
cat /sys/class/leds/rgb:kbd_backlight/max_brightness
```

### Set brightness (example: 128 out of 255):

```bash
echo 128 | sudo tee /sys/class/leds/rgb:kbd_backlight/brightness
```

### Turn it off:

```bash
echo 0 | sudo tee /sys/class/leds/rgb:kbd_backlight/brightness
```

### Full brightness:

```bash
echo 255 | sudo tee /sys/class/leds/rgb:kbd_backlight/brightness
```

---

## 🧠 Optional: Auto-enable Backlight at Boot

Create a systemd service:

```bash
sudo nano /etc/systemd/system/kbd-backlight.service
```

Paste:

```ini
[Unit]
Description=Set keyboard backlight at boot
After=multi-user.target

[Service]
ExecStart=/bin/bash -c 'echo 128 > /sys/class/leds/rgb:kbd_backlight/brightness'
Type=oneshot
RemainAfterExit=true

[Install]
WantedBy=multi-user.target
```

Enable it:

```bash
	sudo systemctl daemon-reexec
	sudo systemctl daemon-reload
	sudo systemctl enable kbd-backlight.service
```

---

## 🛡 Secure Boot Reminder

This **will not work** unless Secure Boot is disabled.  
To disable it:

1. Reboot and enter BIOS (usually `F2` or `Del`).
    
2. Find **Secure Boot** under "Boot" or "Security".
    
3. Set to **Disabled**.
    
4. Save and reboot.
    

---

## 🧼 To Uninstall (Optional)

If you ever want to remove it:

```bash
cd ~/tuxedo-keyboard
sudo make uninstall
sudo rm -f /etc/systemd/system/kbd-backlight.service
sudo systemctl daemon-reload
```

---

Let me know if you want this saved to a `.md` file or exported to PDF for safekeeping.


## Fixing other issues
### **Option 3: Fix the Kernel Issue Safely (If You Must Use `apt`)**

If you prefer `apt` but want minimal changes:

1. **Remove the failing hook** (doesn’t affect TUXEDO keyboard yet):
    
    bash
    
    sudo mv /etc/kernel/postinst.d/resign-tuxedo /tmp/  # Disable without deleting
    sudo dpkg --configure -a  # Finish setup
    
2. **Install .NET SDK normally**:
    
    bash
    
    sudo apt install dotnet-sdk-8.0
    
3. **Re-enable TUXEDO signing later if needed**:
    
    bash
    
    sudo mv /tmp/resign-tuxedo /etc/kernel/postinst.d/