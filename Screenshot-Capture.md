Screenshot capture demonstrates visual reconnaissance capabilities in C2 frameworks. This feature allows educational exploration of desktop monitoring and visual intelligence gathering techniques used in real-world scenarios.

## Screenshot Functionality

### **Windows Screenshot Support**
Shadow Command C2 provides comprehensive screenshot capabilities for Windows targets:

**Supported Platforms:**
- ✅ Windows 7/8/10/11 (all editions)
- ✅ Windows Server 2012/2016/2019/2022
- ✅ Both desktop and server environments
- ✅ Multi-monitor setups (captures primary display)
- ✅ Various screen resolutions and DPI settings

### **Linux Screenshot Limitations**
```bash
screenshot
[!] Linux Screenshot is not supported :(

# Reason: Framework currently lacks Linux GUI capture
# Educational Note: Real C2 frameworks often have limited Linux GUI support
```

## Screenshot Commands

### **Basic Screenshot Capture**
```bash
# Simple screenshot
screenshot
[*] Taking screenshot...
[+] Screenshot captured: screenshot_BEACON001_20250804_103045.png
[+] Saved to: C:\ShadowCommand\Downloads\

# Screenshot with custom path
screenshot ./screenshots/
[*] Taking screenshot...
[+] Screenshot saved to custom location: ./screenshots/
[+] Filename: screenshot_BEACON001_20250804_103045.png
```

## User Account Limitations

### **SYSTEM Account Restrictions**
```bash
# SYSTEM account limitation:
connect BEACON_SYSTEM
whoami
# Output: NT AUTHORITY\SYSTEM

screenshot
[!] FOR REAL!!! Screenshots are not available for SYSTEM accounts
[!] Reason: No access to user desktop session

# Educational note:
# SYSTEM accounts run in Session 0 (services session)
# Desktop screenshots require Session 1+ (user sessions)
# This is a Windows security boundary
```

### **Supported Account Types**
```bash
# ✅ Standard User Accounts
whoami: TESTVM\student
screenshot: ✅ Works - User has desktop session

# ✅ Administrator Accounts  
whoami: TESTVM\admin
screenshot: ✅ Works - Admin has desktop session

# ❌ SYSTEM Accounts
whoami: NT AUTHORITY\SYSTEM
screenshot: ❌ Fails - No desktop session access
```

