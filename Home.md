# 📘Introduction

Welcome to the LKG Discord Music Bot Wiki!

This wiki provides detailed setup instructions and documentation for the LKG Discord Music Bot - a simple and user-friendly Discord bot designed for playing music in your Discord server.

# 🚀Getting Started

## 🖥️Windows (Recommended)

### Using the Configuration Tool

1. Download the application at [Release](https://github.com/valen030/Longkang-Bot/releases), select according to your OS.
2. After download and extract the file, you will see a `LKGBotConfiguration.exe`.
3. Run it and let it download the JAVA and .NET10
4. Copy the code show and follow the link to your browser then use your sub account for verify.
5. [Creating a Discord Bot](#creating-a-discord-bot) if needed, copy paste both token and application ID then save it.
6. Start the bot and click the link to invite your bot to your own server.

The configuration tool can:
- Auto install necessary JAVA and .NET
- Guide you through verification
- Configure all necessary settings automatically
- Install and start the bot service for you

> **Note**: The only requirement is a Discord Bot Token. See the [Creating a Discord Bot](#creating-a-discord-bot) section below for instructions.

---

## 🐧Linux (Only manual ways)

### Prerequisites

- .NET 10 Runtime
!wget https://dot.net/v1/dotnet-install.sh -O dotnet-install.sh --progress=bar:force
!bash dotnet-install.sh --channel 10.0 --install-dir /usr/share/dotnet --verbose
!ln -sf /usr/share/dotnet/dotnet /usr/bin/dotnet
!dotnet --version
- Java Runtime Environment (JRE) 17 or higher (for Lavalink)
sudo apt-get update -qq && sudo apt-get install -y openjdk-17-jre && java -version

### Installation Steps

1. unzip LKGServiceBot.zip -d LKGServiceBot
2. cd LKGServiceBot
3. chmod +x LKGServiceBot

### First Time Setup
1. A log file is produced in the Server folder
2. Look for a code like (XXX-XXX-XXX) go to https://www.google.com/device, select your sub account and verify with the code
3. Back in the log file, there will be a `refreshToken` with bunch of numbers and characters
4. Update the `refreshToken` in `application.yml`
5. Follow the [Creating a Discord Bot](#creating-a-discord-bot) if you don't have a discord bot yet
6. Get the **Discord Token** as well as **Application ID**
7. Paste them into your `appsetting.json`
8. After that restart the services and enjoy your music bot
> **Note**: The only requirement is a Discord Bot Token. See the [Creating a Discord Bot](#creating-a-discord-bot) section below for instructions.
---
## 🤖Creating a Discord Bot

Follow these steps to create your Discord bot and get the token:

### Step 1: Create a Discord Application

1. Go to the [Discord Developer Portal](https://discord.com/developers/applications)
2. Click "New Application"
3. Give your application a name (e.g., "LKG Music Bot")
4. Click "Create"

### Step 2: Create a Bot User

1. In your application page, click "Bot" in the left sidebar
2. Click "Add Bot"
3. Confirm by clicking "Yes, do it!"

### Step 3: Get Your Bot Token

1. Under the "TOKEN" section, click "Reset Token"
2. Copy the token and save it securely
3. **Important**: Never share this token publicly!

### Step 4: Configure Bot Permissions

1. Still in the "Bot" section, scroll down to "Privileged Gateway Intents"
2. Enable the following intents:
   - **SERVER MEMBERS INTENT**
   - **MESSAGE CONTENT INTENT**
3. Click "Save Changes"

### Step 5: Invite the Bot to Your Server (Linux)
1. Click "OAuth2" in the left sidebar 
2. Click "URL Generator" 
3. Under "SCOPES", select: - bot - applications.commands 
4. Under "BOT PERMISSIONS", select: - **General Permissions**: View Channels - **Text Permissions**: Send Messages, Embed Links - **Voice Permissions**: Connect, Speak 
5. Copy the generated URL at the bottom 6. Paste the URL in your browser and select your server 7. Click "Authorize"

Your bot should now be in your server!
