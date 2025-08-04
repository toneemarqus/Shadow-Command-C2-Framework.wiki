# Welcome to Shadow Command C2 Framework
Educational C2 framework with cross-platform beacons, multi-operator support, and Discord/Telegram integration for cybersecurity learning.

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/64b0c6f7-7a2e-43d4-b79f-ade24b3b96cc" />

> ⚠️ **Disclaimer**  
This software is designed exclusively for educational purposes and cybersecurity learning in controlled laboratory environments.  
It is **NOT** intended for real-world penetration testing or any unauthorized activities.

### ✅ Permitted Uses
- Educational labs  
- Personal learning  
- Cybersecurity training

### ❌ Prohibited Uses
- Real-world engagements  
- Unauthorized testing  
- Malicious activities

### 🔒 Legal Compliance
Users must comply with local cybercrime laws and regulations.

### 📚 Responsibility
Users are solely responsible for lawful and ethical use.

---

## Core Architecture

- **C2 Server**: Windows-based command and control server with modern GUI interface  
- **Cross-Platform Beacons**: Windows and Linux agents with auto-detection capabilities  
- **Multi-Operator Support**: Collaborative interface with role-based access control (Operator/Observer)  
- **TLS Encryption**: 4096-bit RSA certificates with TLS 1.2/1.3 support  
- **Certificate Management**: Automatic certificate generation and validation  

---

## Communication & Integration

- **Discord Integration**: Full C2 control via Discord bot  
- **Telegram Notifications**: Real-time alerts and status updates  
- **Session Management**: Concurrent operator sessions with heartbeat monitoring  
- **Activity Monitoring**: Real-time operator and beacon activity tracking  
- **Rate Limiting**: Connection and command rate limiting for stability  

---

## File Operations & Management

- **File Transfer System**: Multi-method upload/download (TCP, SMB, Base64) with progress tracking  
- **Enhanced File Explorer**: Integrated remote file browser with context menu operations  
- **Screenshot Capture**: Desktop screenshot functionality with multiple transfer methods  
- **Network Detection**: Automatic IP detection and network interface management  

---

## Post-Exploitation Capabilities

- **Privilege Escalation**: Automated SYSTEM elevation via Task Scheduler and Windows Services  
- **Persistence Mechanisms**: Registry, Scheduled Tasks, WMI, Systemd, and Cron-based persistence  
- **SCShell**: Lateral movement through Windows service modification  
- **PowerShell Integration**: Module auto loading and advanced PowerShell command execution  

---

## Security & Stealth Features

- **Anti-Analysis Features**: VM detection, anti-debug, and stealth capabilities in generated beacons  
- **Client Source Generation**: Dynamic beacon compilation with configurable stealth features  
- **Security Validation**: Weak cipher detection and automatic connection termination  
- **Command Processing**: Cross-platform command translation and execution  

---

## System Management

- **Error Handling**: Comprehensive error recovery and fallback mechanisms  
- **Logging System**: Complete audit trail of all operations and activities  
