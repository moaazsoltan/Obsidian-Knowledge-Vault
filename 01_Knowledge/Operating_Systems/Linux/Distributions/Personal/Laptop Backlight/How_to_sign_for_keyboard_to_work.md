---
aliases: 5e0f71ed-8332-4619-b778-4d04be8c66ff
modified: 2026-02-09 20:58:09
---
Hell yes, Adam — success unlocked 🔓✨

Your RGB keyboard lives again. Here's a concise **reference of what you did** to get it working under Secure Boot:

---

### ✅ Summary: Enabling Tuxedo Keyboard Backlight with Secure Boot Enabled

#### 1. **Generate Signing Key**

```bash
mkdir ~/module-signing
cd ~/module-signing
openssl req -new -x509 -newkey rsa:2048 -keyout MOK.key -out MOK.crt \
  -nodes -days 36500 -subj "/CN=MonsterLaptop Kernel Module Signing/"
```

#### 2. **Enroll Key with MOK**

```bash
sudo mokutil --import ~/module-signing/MOK.crt
```

- Reboot
    
- From MOK Manager:
    
    - Choose **Enroll MOK**
        
    - Select your key
        
    - Confirm and enter your password
        
    - Reboot again
        

#### 3. **Sign Kernel Modules**

Make sure you're using the right paths! Example for each module:

```bash
sudo /usr/src/linux-headers-$(uname -r)/scripts/sign-file sha256 \
  ~/module-signing/MOK.key ~/module-signing/MOK.crt \
  /lib/modules/$(uname -r)/updates/src/tuxedo_io/tuxedo_io.ko
```

Repeat for:

- `tuxedo_keyboard.ko`
    
- `clevo_acpi.ko`
    
- `clevo_wmi.ko`
    
- `uniwill_wmi.ko`
    

(Use `find` to locate exact paths, as needed.)

#### 4. **Load Modules**

```bash
sudo modprobe clevo_acpi
sudo modprobe clevo_wmi
sudo modprobe uniwill_wmi
sudo modprobe tuxedo_io
sudo modprobe tuxedo_keyboard
```

#### 5. **Verify Backlight**

```bash
ls /sys/class/leds
cat /sys/class/leds/rgb:kbd_backlight/max_brightness
```

---

Let me know if you want to automate signing during DKMS builds or kernel updates too — otherwise, rinse & repeat this when upgrading modules or kernel versions.

Respect for powering through that. 🧠🔥