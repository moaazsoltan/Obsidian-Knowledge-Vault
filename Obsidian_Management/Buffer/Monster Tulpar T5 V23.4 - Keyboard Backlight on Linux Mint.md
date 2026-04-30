---
tags: 
aliases: 5f917360-3b29-4a00-893a-f6d2758b6f57
created: 2025-09-07 15:53:59
modified: 2025-09-07 15:53:59
visit-later: true
parent: 
updated: 2025-11-24T21:41
---
# 🧑‍💻 Monster Tulpar T5 V23.4 — Keyboard Backlight on Linux Mint

This is a **complete reference** of the process I followed to get the keyboard backlight working with **Secure Boot enabled**.

---

## 📦 Requirements

- Linux Mint / Ubuntu 24.04 based system
- Kernel headers installed
- gcc / build tools
- Secure Boot **enabled**
- NVIDIA iGPU requires SB enabled, but driver signing via **MOK** fixes backlight drivers

---

## 🗂️ Key Directories & Files

- **Kernel modules (built by DKMS):**  
  `/lib/modules/$(uname -r)/updates/dkms/`

- **MOK keys (Machine Owner Key):**  
  - Private key: `/root/mok/MOK.priv`  
  - Public certificate: `/root/mok/MOK.der`  

- **Auto-load list (ensures modules always load):**  
  `/etc/modules-load.d/tuxedo.conf`

- **Auto-resign hook (resigns after kernel updates):**  
  `/etc/kernel/postinst.d/zz-resign-tuxedo`  
  → logs to `/var/log/tuxedo-resign.log`

---

## 🛠 Step 1 — Install Build Dependencies

```bash
sudo apt update
sudo apt install -y git build-essential linux-headers-$(uname -r)
```

---

## 🛠 Step 2 — Build & Install TUXEDO Keyboard Driver

```bash
git clone https://github.com/tuxedocomputers/tuxedo-keyboard.git
cd tuxedo-keyboard
make clean
make
sudo make install
```

Modules appear under:  
`/lib/modules/<kernel>/updates/dkms/`

---

## 🔑 Step 3 — Create & Enroll MOK Key

```bash
sudo mkdir -p /root/mok
cd /root/mok

# Generate new key (valid ~100 years)
sudo openssl req -new -x509 -newkey rsa:2048   -keyout MOK.priv -outform DER -out MOK.der   -nodes -days 36500 -subj "/CN=MonsterKbd-$(date +%Y%m%d)/"

# Restrict permissions
sudo chmod 600 /root/mok/MOK.priv
sudo chmod 644 /root/mok/MOK.der

# Import public cert
sudo mokutil --import /root/mok/MOK.der
```

👉 On reboot, the **MOK Manager (blue screen)** appears.  
Enroll the key with the password you set.

Verify after reboot:
```bash
mokutil --list-enrolled | grep MonsterKbd
```

---

## 🛠 Step 4 — Re-sign Kernel Modules with MOK

### Manual test on one module:
```bash
SIG=/usr/src/linux-headers/$(uname -r)/scripts/sign-file
PRIV=/root/mok/MOK.priv
PUB=/root/mok/MOK.der
MOD=$(modinfo -n tuxedo_keyboard)

TMP=$(mktemp --suffix=.ko)
sudo zstd -d -f -q -o "$TMP" "$MOD"
sudo "$SIG" sha256 "$PRIV" "$PUB" "$TMP"
sudo zstd -19 -f -q -o "$MOD" "$TMP"
sudo rm -f "$TMP"

sudo depmod -a
modinfo -F signer tuxedo_keyboard   # → MonsterKbd-YYYYMMDD
```

### Script to sign all modules:
Saved as `/root/sign-tuxedo-all.sh`

```bash
#!/bin/bash
set -euo pipefail
KV="$(uname -r)"
SIG="/usr/src/linux-headers/${KV}/scripts/sign-file"
PRIV="/root/mok/MOK.priv"
PUB="/root/mok/MOK.der"

sign_one () {
  local name="$1" path tmp
  path="$(modinfo -k "$KV" -n "$name" 2>/dev/null || true)"
  [ -n "$path" ] && [ -f "$path" ] || return 0
  case "$path" in
    *.ko.zst) tmp="$(mktemp --suffix=.ko)"
              zstd -d -f -q -o "$tmp" "$path"
              "$SIG" sha256 "$PRIV" "$PUB" "$tmp"
              zstd -19 -f -q -o "$path" "$tmp"
              rm -f "$tmp" ;;
    *.ko)     "$SIG" sha256 "$PRIV" "$PUB" "$path" ;;
  esac
}
for m in tuxedo_io tuxedo_keyboard clevo_acpi clevo_wmi uniwill_wmi; do
  sign_one "$m"
done
depmod -a
```

Run:
```bash
sudo /root/sign-tuxedo-all.sh
```

---

## 🔌 Step 5 — Load Modules

```bash
sudo modprobe tuxedo_io
sudo modprobe tuxedo_keyboard
sudo modprobe clevo_acpi clevo_wmi uniwill_wmi
```

Verify:
```bash
ls /sys/class/leds | grep kbd
```

---

## 💡 Step 6 — Control Backlight

```bash
# Maximum brightness level
cat /sys/class/leds/rgb:kbd_backlight/max_brightness

# Set brightness (0–255)
echo 128 | sudo tee /sys/class/leds/rgb:kbd_backlight/brightness
```

Backlight keys (Fn + key) also work once module is active.

---

## 🔁 Step 7 — Make It Persistent

### Auto-load modules every boot
`/etc/modules-load.d/tuxedo.conf`
```
tuxedo_io
tuxedo_keyboard
clevo_acpi
clevo_wmi
uniwill_wmi
```

### Auto-resign after kernel updates
`/etc/kernel/postinst.d/zz-resign-tuxedo`
```bash
#!/bin/sh
LOG="/var/log/tuxedo-resign.log"
KV="$2"; [ -n "$KV" ] || KV="$(uname -r)"
SIG="/usr/src/linux-headers/${KV}/scripts/sign-file"
PRIV="/root/mok/MOK.priv"; PUB="/root/mok/MOK.der"

sign_one() {
  MODNAME="$1"
  MODPATH="$(modinfo -k "$KV" -n "$MODNAME" 2>/dev/null || true)"
  [ -n "$MODPATH" ] && [ -f "$MODPATH" ] || return 0
  case "$MODPATH" in
    *.ko.zst) TMP="$(mktemp --suffix=.ko)"
              zstd -d -f -q -o "$TMP" "$MODPATH" || exit 0
              "$SIG" sha256 "$PRIV" "$PUB" "$TMP" || { rm -f "$TMP"; exit 0; }
              zstd -19 -f -q -o "$MODPATH" "$TMP" || { rm -f "$TMP"; exit 0; }
              rm -f "$TMP" ;;
    *.ko)     "$SIG" sha256 "$PRIV" "$PUB" "$MODPATH" || true ;;
  esac
}
for m in tuxedo_io tuxedo_keyboard clevo_acpi clevo_wmi uniwill_wmi; do
  sign_one "$m"
done
depmod -a "$KV" || true
exit 0
```

Make executable:
```bash
sudo chmod +x /etc/kernel/postinst.d/zz-resign-tuxedo
```

---

## 🧾 Troubleshooting

- **Key rejected by service** → Module not signed with enrolled MOK.  
  Check:
  ```bash
  modinfo -F signer tuxedo_keyboard
  ```
  Must say `MonsterKbd-YYYYMMDD`.

- **No `/sys/class/leds/rgb:kbd_backlight/`** → Module didn’t load.  
  Check:
  ```bash
  dmesg | grep -i tuxedo
  ```

- **After kernel update, modules unsigned again** → Ensure hook exists at `/etc/kernel/postinst.d/zz-resign-tuxedo`.

- **Backlight doesn’t persist after reboot** → Add a systemd unit to set brightness, though many Clevo models auto-restore state.

---

## ✅ Final State

- Secure Boot: **Enabled**  
- NVIDIA: **Works**  
- Backlight: **Works** via Fn keys or `/sys/class/leds`  
- Persistence: Auto-load + auto-sign ensures it survives updates  
- Keys backed up at:  
  - `/root/mok/MOK.priv` (keep safe!)  
  - `/root/mok/MOK.der`