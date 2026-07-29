# 🔍 Step 1: Reconnaissance (Scanning)

## 🎯 What I Did

I scanned the target to find open ports and services.

---

## 🛠️ Commands I Used

### Basic Scan

```bash
nmap -sV -sC <TARGET_IP>
```

**What this does:**
- `-sV` = Find what services are running
- `-sC` = Run basic scripts for more info
- `<TARGET_IP>` = The IP TryHackMe gives you

### What I Found

```
PORT     STATE SERVICE VERSION
21/tcp   open  ftp     vsftpd 3.0.3
22/tcp   open  ssh     OpenSSH 7.6p1
23/tcp   open  telnet  Linux telnetd
445/tcp  open  smb     Samba smbd 4.7.6
```

**Important findings:**
- Port 21: FTP (File Transfer)
- Port 22: SSH (Secure Shell)
- Port 23: Telnet (Remote Login)
- Port 445: SMB (File Sharing)

---

## 🤔 What Are These Services?

| Service | Port | What It Does |
|---------|------|-------------|
| **FTP** | 21 | Transfer files |
| **SSH** | 22 | Secure remote login |
| **Telnet** | 23 | Remote login (NOT secure) |
| **SMB** | 445 | Windows file sharing |

---

## 🚀 Next Step

Let's enumerate SMB → [02-smb-enumeration](../02-smb-enumeration/)

---

**Made with 💜 by Swoyon**
