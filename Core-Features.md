## Framework Architecture Overview

Shadow Command C2 is built with a modular architecture designed for educational exploration of C2 concepts.

### Core Components

#### **C2 Server (`C2Server.cs`)**
The central command and control server that manages all beacon connections and operator sessions.

**Key Features:**
- Multi-threaded client handling
- TLS certificate management
- Operator authentication
- Real-time activity monitoring
- Automatic IP detection
- Connection rate limiting

#### **Client Handler (`ClientHandler.cs`)**
Manages individual beacon connections with platform-specific capabilities.

**Key Features:**
- TLS/Plain text connection support
- Cross-platform command translation
- System information gathering
- Response filtering and processing
- Heartbeat monitoring
- Connection status tracking

#### **Command Processor (`C2CommandProcessor.cs`)**
Handles command parsing, execution, and response formatting.

**Key Features:**
- Cross-platform command mapping
- PowerShell integration
- Help system generation
- Command history tracking
- Error handling and recovery

#### **Multi-Operator Manager (`MultiplayerManager.cs`)**
Enables collaborative learning through multiple operator connections.

**Key Features:**
- Role-based access control (Operator/Observer)
- Secure operator authentication
- Session management and isolation
- Real-time activity broadcasting
- Heartbeat monitoring

### Supporting Modules

#### **File Transfer Manager (`FileTransferManager.cs`)**
```
Features:
├── Multiple transfer methods (TCP, SMB, Base64)
├── Progress tracking and speed calculation
├── Large file chunking and optimization
├── Cross-platform path handling
├── Permission validation
└── Error recovery and fallback
```

#### **Persistence Manager (`PersistenceManager.cs`)**
```
Capabilities:
├── Windows Persistence
│   ├── Registry autorun (HKCU/HKLM)
│   ├── Scheduled tasks with SYSTEM privileges
│   ├── Startup folder installation
│   └── WMI event subscriptions
└── Linux Persistence
    ├── Systemd service creation
    ├── Cron job installation
    ├── Profile script modification
    └── Timed persistence with cleanup
```

#### **Privilege Escalation Manager (`PrivilegeEscalationManager.cs`)**
```
Methods:
├── Task Scheduler elevation
├── Windows Service elevation  
├── Custom agent upload support
├── SYSTEM privilege validation
└── Automatic cleanup procedures
```

#### **SCShell Pivot Manager (`SCShellPivotManager.cs`)**
```
Capabilities:
├── Service modification for lateral movement
├── Remote system authentication
├── Service configuration backup/restore
├── Multi-target pivot support
└── Automatic cleanup and restoration
```

## Educational Architecture Benefits

### **Modular Design for Learning**
Each component can be studied independently:
- **Networking**: Study TLS implementation in certificate manager
- **Authentication**: Examine operator validation in multiplayer manager
- **File Operations**: Learn transfer protocols in file manager
- **Persistence**: Understand various persistence techniques
- **Privilege Escalation**: Study Windows privilege boundaries

### **Observable Security Patterns**
The framework demonstrates:
- **Secure Communication**: TLS implementation with certificate validation
- **Access Control**: Role-based permissions and session management
- **Error Handling**: Comprehensive exception handling and recovery
- **Logging**: Complete audit trails for educational review
- **Resource Management**: Proper cleanup and resource disposal
