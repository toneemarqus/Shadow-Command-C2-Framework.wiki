The Telegram integration demonstrates how messaging platforms can be used for C2 notifications and monitoring. This feature provides real-time alerts about beacon activities and system events for educational purposes.

## Telegram Bot Setup

### Step 1: Create Telegram Bot

1. **Start Chat with BotFather**
   ```
   Open Telegram and search for: @BotFather
   Start a conversation
   ```

2. **Create New Bot**
   ```
   Send: /newbot
   Bot Name: ShadowCommand_Lab_Bot
   Bot Username: shadowcommand_lab_bot
   
<img width="496" height="389" alt="image" src="https://github.com/user-attachments/assets/129abb3d-1adf-46a2-93f2-c11816e014f2" />
 

   ```

3. **Get Your Chat ID**
   ```
   Search for: @userinfobot
   Start conversation
   Send: /start
   
   Response will include your Chat ID: 987654321
<img width="490" height="157" alt="image" src="https://github.com/user-attachments/assets/57040197-b8a8-4d1d-8d67-b8f7f4fe68bc" />

   ```

### Step 2: Framework Configuration


# Configure Telegram in framework
Open the telegram configuration file and put both token and chat ID inside it and make sure the enable is set to true.

# Example:
<img width="550" height="298" alt="image" src="https://github.com/user-attachments/assets/8e6bf306-2ec4-42cb-9c59-960b4c0d254e" />

Start the bot and restart you C2 and start new beacon, once connected, a notification will be sent to the telegram bot you created:
<img width="558" height="566" alt="image" src="https://github.com/user-attachments/assets/c8f2be43-c1fd-4179-af92-fd6c1e4bdd9c" />



#### **File Operations**
```
📁 File download completed

**Beacon:** BEACON_001
**Operation:** Download
**File:** document.pdf
**Size:** 2.5 MB
**Status:** Success
**Location:** C:\ShadowCommand\Downloads\
```

### **`telegram_config.txt`**
```ini
# Telegram Bot Configuration for Educational Use
# Set enabled=true once you've entered your token and chat ID
enabled=true

# Enter your bot token from @BotFather  
token=123456789:ABCdefGHIjklMNOpqrsTUVwxyz

# Enter your chat ID (you can get this from @userinfobot)
chatid=987654321

# File format: key=value, one setting per line
# Restart the C2 server after editing this file
```

