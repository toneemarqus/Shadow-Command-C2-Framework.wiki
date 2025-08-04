## 🧩 Running Shadow Command

Once you’ve **downloaded or built Shadow Command**, the `Release` folder should contain the following files:
<img width="779" height="318" alt="image" src="https://github.com/user-attachments/assets/db39dff6-9daf-4dad-92c4-632ab087f151" />

> ⚠️ Make sure the **.NET 8.0 SDK** is installed before starting the C2.

---

### ▶️ Starting the C2

- Run `ShadowCommand.exe`.
- Upon first launch:
  - A certificate file will be automatically generated.
  - A password will also be created and stored securely.

> 📝 If you prefer to use your **own signed certificate**, place the certificate file in the same directory and update the password accordingly.
<img width="729" height="366" alt="image" src="https://github.com/user-attachments/assets/6801a89f-644b-4424-8cce-ea52c37a83cd" />

Once started, the C2 interface will launch and be ready for client connections.
<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/dd2c3587-e5c7-4b4e-8ebb-857212276a0b" />

---

### 🛠️ Building the Client Executable

Before starting your first connection (beacon), you need to build the client binary that establishes a reverse shell over TLS to the C2 server:

1. Click on **Build Client**.
2. Modify the **IP address** if necessary.
3. Click **Build**.
<img width="331" height="186" alt="image" src="https://github.com/user-attachments/assets/c79192b6-8589-42c4-b309-b56bd98328c0" />

A folder will be generated containing the new client executable.

<img width="309" height="320" alt="image" src="https://github.com/user-attachments/assets/556fa6a4-2fb1-4507-8823-7bf100cfc81e" />

---

### 📁 Final Setup

- Copy the generated **client executable** into the main C2 folder — this allows it to be used for internal C2 operations.
<img width="784" height="429" alt="image" src="https://github.com/user-attachments/assets/b3cb3e24-09d5-427e-9fcd-0dbb4ba3d7b4" />

---

### 🚨 Starting Your First Beacon

To initiate your first beacon connection:

1. Start the C2 server.
2. Copy the **client executable** to the **victim machine**.
3. Run the client to establish a connection back to the C2 server.
<img width="1912" height="1039" alt="image" src="https://github.com/user-attachments/assets/ced757ef-68af-4974-b1ca-cd8c0e81e617" />

