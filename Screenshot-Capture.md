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
# Simply right click on a beacon and select screenshot or just type screenshot and send the command
screenshot
```
Once done the screenshot saved output file will automaticly open:whci is usually : C:\Users\<user>\Documents\C2Downloads

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/a0fc8f76-76da-4d57-b0d0-8f0898775923" />