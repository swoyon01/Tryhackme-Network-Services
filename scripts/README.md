# 🛠️ Useful Scripts

## Scripts I Used

### Nmap Service Scan

```bash
#!/bin/bash
# scan.sh
# Usage: ./scan.sh <target_ip>

echo "🔍 Scanning $1..."
nmap -sV -sC $1
echo "✅ Done!"
```

### enum4linux Quick Run

```bash
#!/bin/bash
# smb-enum.sh
# Usage: ./smb-enum.sh <target_ip>

echo "📂 Enumerating SMB on $1..."
enum4linux -a $1 > smb-results.txt
echo "✅ Results saved to smb-results.txt"
```

### Hydra Brute Force

```bash
#!/bin/bash
# brute.sh
# Usage: ./brute.sh <target_ip> <service>

echo "🔐 Brute forcing $2 on $1..."
hydra -l admin -P /usr/share/wordlists/rockyou.txt $1 $2
echo "✅ Done!"
```

---

**Made with 💜 by Swoyon**
