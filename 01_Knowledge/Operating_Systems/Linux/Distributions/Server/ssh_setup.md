---
aliases: ff3aa765-6656-49a7-9d61-801d32f21b17
modified: 2026-02-09 20:58:18
---
### **Setting Up SSH for Your Homelab (Debian)**  

Since you’ve removed GNOME, **SSH will be your primary way to manage the server**. Here’s how to configure it securely:

---

## **1. Install & Enable SSH (If Not Done Already)**  
If you didn’t select `SSH server` during installation:  
```bash
sudo apt update && sudo apt install openssh-server -y
sudo systemctl enable --now ssh
```

**Check if SSH is running:**  
```bash
sudo systemctl status ssh
```
✅ You should see `active (running)`.

---

## **2. Connect to SSH from Another Machine**  
- **Linux/macOS:**  
  ```bash
  ssh username@your-server-ip
  ```
- **Windows:** Use [PuTTY](https://www.putty.org/) or Windows Terminal.

**Find your server’s IP:**  
```bash
ip a
```
(Look for `inet` under `eth0` or `ens33`.)

---

## **3. Secure Your SSH Server (Critical!)**  
### **A. Change Default Port (Avoids Bots)**  
Edit `/etc/ssh/sshd_config`:  
```bash
sudo nano /etc/ssh/sshd_config
```
Uncomment/modify:  
```ini
Port 2222  # Or any unused port (1024-65535)
```
**Restart SSH:**  
```bash
sudo systemctl restart ssh
```
Now connect using:  
```bash
ssh -p 2222 username@ip
```

### **B. Disable Root Login (Prevents Attacks)**  
In `/etc/ssh/sshd_config`:  
```ini
PermitRootLogin no
```

### **C. Use SSH Key Authentication (More Secure Than Passwords)**  
1. **Generate keys on your local machine:**  
   ```bash
   ssh-keygen -t ed25519
   ```
   (Just press Enter to save in `~/.ssh/id_ed25519`.)  

2. **Copy the public key to your server:**  
   ```bash
   ssh-copy-id -p 2222 username@ip
   ```
   (If `ssh-copy-id` fails, manually add `~/.ssh/id_ed25519.pub` to `~/.ssh/authorized_keys` on the server.)  

3. **Disable password login (after testing keys!):**  
   ```ini
   PasswordAuthentication no
   ```

### **D. Enable Fail2Ban (Blocks Brute-Force Attacks)**  
```bash
sudo apt install fail2ban
sudo systemctl enable fail2ban
```

---

## **4. Optional: Persistent Access with SSH Config**  
On your **local machine**, edit `~/.ssh/config`:  
```ini
Host homelab  
    HostName your-server-ip  
    Port 2222  
    User username  
    IdentityFile ~/.ssh/id_ed25519
```
Now just run:  
```bash
ssh homelab
```

---

## **5. Troubleshooting**  
- **"Connection refused"** → Check if SSH is running (`systemctl status ssh`).  
- **"Permission denied"** → Verify `~/.ssh/authorized_keys` permissions (`chmod 600 ~/.ssh/authorized_keys`).  
- **Firewall blocking SSH?** Allow your custom port:  
  ```bash
  sudo ufw allow 2222/tcp
  sudo ufw enable
  ```

---

### **Final Notes**  
✅ **SSH is now secure & ready for remote management.**  
🔒 **Never expose SSH directly to the internet**—use a VPN (WireGuard) or tailscale if accessing remotely.  

Want to set up **SSH tunneling, SCP, or SFTP** next? Let me know!