# 🌐 TryHackMe Network Services - Complete Walkthrough

> **Beginner Friendly Guide** 🌟
>
> I just completed the Network Services room on TryHackMe! This guide shows everything I did step-by-step.

---

## 📋 Room Info

| 🏷️ Detail | 📋 Value |
|:----------:|:---------|
| **Room Name** | Network Services 🌐 |
| **Platform** | [TryHackMe](https://tryhackme.com) |
| **Difficulty** | 🟡 Medium |
| **Category** | Network Services / SMB / Telnet / FTP |
| **Status** | ✅ Completed |

---

## 🗺️ What I Did (Step by Step)

```
🎯 Step 1: Scan ports with Nmap
    ↓
📂 Step 2: Enumerate SMB (port 445)
    ↓
📞 Step 3: Enumerate Telnet (port 23)
    ↓
📁 Step 4: Enumerate FTP (port 21)
    ↓
💥 Step 5: Exploit and get shell
    ↓
🏆 Step 6: Find all flags!
```

---

## 📁 What's Inside This Repo

```
📂 tryhackme-network-services/
│
├── 📄 README.md              ← You are here!
├── 📄 LICENSE
│
├── 📁 01-reconnaissance/     ← Port scanning
├── 📁 02-smb-enumeration/    ← SMB service enum
├── 📁 03-telnet-enumeration/ ← Telnet service enum
├── 📁 04-ftp-enumeration/    ← FTP service enum
├── 📁 05-exploitation/       ← Getting shell access
├── 📁 06-post-exploitation/  ← Finding flags
│
├── 📁 scripts/               ← Useful scripts
└── 📁 screenshots/           ← Where to add screenshots
```

---

## 🛠️ Tools I Used

| Tool | What It Does |
|------|-------------|
| **Nmap** | Finds open ports and services |
| **enum4linux** | Enumerates SMB/Samba |
| **telnet** | Connects to Telnet service |
| **ftp** | Connects to FTP service |
| **hydra** | Brute forces passwords |
| **nc/netcat** | Gets reverse shell |

---

## 🚀 Quick Commands

```bash
# 1. Scan the target
nmap -sV -sC <TARGET_IP>

# 2. Enumerate SMB
enum4linux -a <TARGET_IP>

# 3. Connect to Telnet
telnet <TARGET_IP> 23

# 4. Connect to FTP
ftp <TARGET_IP>

# 5. Brute force (if needed)
hydra -l <username> -P <wordlist> <TARGET_IP> <service>
```

---

## 📖 Full Walkthrough

| Step | What I Did | Link |
|:----:|:-----------|:----:|
| 1 | 🔍 Scanning | [01-reconnaissance](01-reconnaissance/) |
| 2 | 📂 SMB Enum | [02-smb-enumeration](02-smb-enumeration/) |
| 3 | 📞 Telnet Enum | [03-telnet-enumeration](03-telnet-enumeration/) |
| 4 | 📁 FTP Enum | [04-ftp-enumeration](04-ftp-enumeration/) |
| 5 | 💥 Exploitation | [05-exploitation](05-exploitation/) |
| 6 | 🏆 Flags | [06-post-exploitation](06-post-exploitation/) |

---

## ⚠️ Important Note

> This is for **learning only**!
>
> Only test systems you **own** or have **permission** to test!

---

## 🙋 About Me

Hi! I'm **Swoyon** and I'm learning cybersecurity! 🔥

This is my walkthrough of the Network Services room. I hope it helps other beginners!

**Made with 💜 by Swoyon**

⭐ Star this repo if it helped you!
