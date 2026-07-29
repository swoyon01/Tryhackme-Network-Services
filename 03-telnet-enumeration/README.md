# 📞 Step 3: Telnet Enumeration

## 🎯 What I Did

I connected to the Telnet service to see what's running.

---

## 🛠️ Commands I Used

### Connect to Telnet

```bash
telnet <TARGET_IP> 23
```

**What I saw:**
```
Trying <TARGET_IP>...
Connected to <TARGET_IP>.
Escape character is '^]'.

SKIDY'S BACKDOOR. Enter the password:
```

**Interesting!** It's a custom backdoor.

---

## 🔐 Finding the Password

I found the password from:
- SMB share files
- Or brute force with hydra

```bash
# Brute force Telnet
hydra -l <username> -P /usr/share/wordlists/rockyou.txt <TARGET_IP> telnet
```

---

## 🚀 Next Step

Let's check FTP → [04-ftp-enumeration](../04-ftp-enumeration/)

---

**Made with 💜 by Swoyon**
