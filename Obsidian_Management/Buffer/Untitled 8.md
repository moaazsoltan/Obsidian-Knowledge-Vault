---
tags: 
aliases: fd060a89-576b-4e74-b1e9-6ee06ce5dac2
created: 2025-07-09 15:05:12
modified: 2025-07-09 15:05:12
visit-later: true
updated: 2025-11-24T21:41
---
# `= this.file.name`

# Clevo/Tuxedo Keyboard Backlight under Secure Boot

A step-by-step Obsidian‑friendly reference to install, sign, and load Clevo/Tuxedo keyboard backlight drivers on Linux Mint with Secure Boot enabled. Includes troubleshooting notes.

---

## 📋 Table of Contents


    

---

## Prerequisites

- **OS:** Linux Mint (Ubuntu‑based) with EFI & Secure Boot
    
- **Tools:** `git`, `openssl`, `mokutil`, kernel headers & build tools
    
- **Directories:**
    
    - `~/module-signing/` for MOK files
        
    - `~/Archive/tuxedo-keyboard/` for archived driver source
        

---

## 1. Prepare Signing Key

```bash
mkdir -p ~/module-signing && cd ~/module-signing
openssl req -new -x509 -newkey rsa:2048 \
  -nodes -keyout MOK.key -out MOK.crt \
  -days 36500 \
  -subj "/CN=MonsterLaptop Kernel Module Signing/"
# Convert PEM to DER
openssl x509 -in MOK.crt -outform DER -out MOK.der
```

**Outputs:**

- `MOK.key` (private key, PEM)
    
- `MOK.crt` (certificate, PEM)
    
- `MOK.der` (certificate, DER)
    

---

## 2. Enroll MOK Certificate

```bash
sudo mokutil --import ~/module-signing/MOK.der
# Set one-time password when prompted
sudo reboot
```

On reboot:

1. Let system sit at POST (no keypresses).
    
2. **Blue MOK Manager** appears:
    
    - **Enroll MOK** → **Continue** → **Yes**
        
    - Enter your password → **Reboot**
        

Verify in Linux:

```bash
mokutil --list-enrolled | grep "MonsterLaptop"
```

---

## 3. Toggle Secure Boot (if needed)

If you never saw MOK Manager:

1. In BIOS/UEFI, disable Secure Boot → reboot → `mokutil --sb-state` should show **disabled**.
    
2. Re-enable Secure Boot → reboot → `mokutil --sb-state` should show **enabled**.
    
3. Re-import `MOK.der` if `mokutil --list-new` is empty.
    

---

## 4. Build & Install Modules

From archived source:

```bash
cd ~/Archive/tuxedo-keyboard
make clean && make
sudo mkdir -p /lib/modules/$(uname -r)/updates
sudo cp src/*.ko src/tuxedo_io/*.ko /lib/modules/$(uname -r)/updates/
sudo depmod -a
```

_Uses uncompressed `.ko` to avoid DKMS `.zst` complexity._

---

## 5. Sign Installed Modules

Locate sign tool:

```bash
SIGN_TOOL="/usr/src/linux-headers-$(uname -r)/scripts/sign-file"
```

Sign each `.ko`:

```bash
for mod in tuxedo_keyboard clevo_acpi clevo_wmi uniwill_wmi tuxedo_io; do
  sudo $SIGN_TOOL sha256 \
    ~/module-signing/MOK.key ~/module-signing/MOK.crt \
    "/lib/modules/$(uname -r)/updates/${mod}.ko"
done
sudo depmod -a
```

---

## 6. Load & Verify Backlight

```bash
sudo modprobe clevo_acpi
sudo modprobe clevo_wmi
sudo modprobe uniwill_wmi
sudo modprobe tuxedo_io
sudo modprobe tuxedo_keyboard
```

Check interface and brightness:

```bash
ls /sys/class/leds  # → rgb:kbd_backlight
cat /sys/class/leds/rgb:kbd_backlight/max_brightness
echo 128 | sudo tee /sys/class/leds/rgb:kbd_backlight/brightness
```

---

## Troubleshooting

### MOK Enrollment Issues

- **Check pending:** `mokutil --list-new`
    
- **Re-import if empty:** `sudo mokutil --import ~/module-signing/MOK.der`
    
- **Ensure shim is default:** `efibootmgr -v | grep shimx64.efi`
    

### sign-file Not Found

- **Locate script:** `find /usr/src/linux-headers-$(uname -r) -name sign-file`
    
- **Use exact path** in `SIGN_TOOL` variable.
    

### Wrong Module Loaded

- **Check loaded path:** `modinfo -n clevo_acpi`
    
- **Remove DKMS zst:** `sudo rm /lib/modules/$(uname -r)/updates/dkms/*.ko.zst`
    
- **Use uncompressed `/updates/*.ko`** instead.
    

### Per-module Signing Test

```bash
for m in clevo_acpi clevo_wmi uniwill_wmi tuxedo_io tuxedo_keyboard; do
  echo "Testing $m"
  sudo $SIGN_TOOL sha256 ~/module-signing/MOK.key ~/module-signing/MOK.crt \
    "/lib/modules/$(uname -r)/updates/${m}.ko"
  sudo depmod -a
  sudo modprobe -r $m || true
  sudo modprobe $m && echo "$m loaded" || echo "$m failed"
done
```

### Secure Boot Verification

```bash
mokutil --sb-state
mokutil --list-enrolled
```

---

## Optional: DKMS Automation

1. Copy source to `/usr/src/tuxedo-keyboard-<version>/`.
    
2. Add `post-install.sh` hook signing `/updates/dkms/*.ko.zst`.
    
3. Register and build via `dkms add`, `dkms build/install`.
    

---

_Save this note in Obsidian for quick recall upon kernel updates or system reinstall._