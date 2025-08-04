Privilege escalation in Shadow Command C2 demonstrates techniques for elevating from Administrator to SYSTEM privileges on Windows systems. This educational feature helps to understand Windows privilege boundaries and elevation techniques used in real-world scenarios.

## Windows Privilege Levels

### **Understanding Privilege Hierarchy**
```bash
# Windows privilege levels (lowest to highest):
👤 Standard User        # Limited system access
👑 Administrator       # High privileges, but UAC restrictions
⚡ SYSTEM             # Highest privileges, no restrictions
🖥️ Computer Account    # Machine-level authentication
```

## Privilege Escalation **Task Scheduler Elevation**



#### **Basic Task Scheduler Method**
```bash
# Command: getsystem
```
You can also right-click on any administrator-level beacon and select "getsystem". If the client executable file is present in the C2 directory, it will be automatically used and uploaded to the victim's machine for privilege escalation. If it's not available, a prompt will appear asking you to upload the client executable manually.
<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/f1d19691-1e69-40fd-815e-519f16c16c31" />




## Prerequisites & Requirements

### **Required Conditions**
```bash
# Prerequisites for successful privilege escalation:
✅ Current beacon must have Administrator privileges
✅ Target system must be Windows (7/8/10/11/Server)
✅ UAC can be enabled (methods work with UAC)
✅ Network connectivity for new beacon connection
✅ Sufficient disk space for temporary files
```

