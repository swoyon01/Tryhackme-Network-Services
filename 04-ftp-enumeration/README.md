# 📁 Step 4: FTP Enumeration

## 🎯 What I Did

I connected to the FTP service to find files and credentials.

---

## 🛠️ Commands I Used

### Connect to FTP

```bash
ftp <TARGET_IP>
```

**Or anonymous login:**
```bash
ftp -a <TARGET_IP>
```

**Username:** `anonymous`
**Password:** (blank or any email)

### What I Found

```
Connected to <TARGET_IP>.
220 (vsFTPd 3.0.3)
Name: anonymous
331 Please specify the password.
Password:
230 Login successful.
```

### List and Download Files

```bash
# Inside FTP
ls
get file.txt
```

---

## 📊 What I Found

| Finding | Value |
|---------|-------|
| Anonymous Login | Allowed |
| Files | Interesting files found |

---

## 🚀 Next Step

Let's exploit! → [05-exploitation](../05-exploitation/)

---

**Made with 💜 by Swoyon**
