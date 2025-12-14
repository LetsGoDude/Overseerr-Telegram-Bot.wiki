# Overseerr Telegram Bot Wiki

Welcome to the **Overseerr Telegram Bot** Wiki! This comprehensive guide covers everything you need to know about setting up, configuring, using, and troubleshooting the bot (v4.0.0+). The bot enables seamless interaction with your Overseerr media management server from Telegram, offering features like media search, title requests, issue reporting, notification management, and user administration.

## Table of Contents

- [Home](#home)
- [Installation](#installation)
  - [Docker Installation (Without Compose)](#docker-installation-without-compose)
  - [Docker Installation (With Compose)](#docker-installation-with-compose)
  - [Source Installation (Ubuntu/Linux)](#source-installation-ubuntulinux)
  - [NAS Container Setup](#nas-container-setup)
- [Configuration](#configuration)
- [Usage](#usage)
  - [Commands](#commands)
  - [Authentication (Email & Plex)](#authentication-email--plex)
  - [Group Mode (Smart Auth)](#group-mode-smart-auth)
  - [User Management](#user-management)
  - [Notification Management](#notification-management)
  - [Issue Reporting](#issue-reporting)
- [Operation Modes](#operation-modes)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [FAQ](#faq)

---

## Home

The **Overseerr Telegram Bot** integrates with your Overseerr server to provide a powerful Telegram-based interface for managing your media library.

**Key Features v4.0.0:**
*   **Search & Request:** Find and request movies/shows in 1080p or 4K.
*   **Plex Login:** Authenticate using your Plex account (PIN flow) or Overseerr Email.
*   **Smart Group Mode:** Secure authentication in group chats without disabling privacy settings.
*   **Admin Dashboard:** Interactive menu for managing the bot directly from Telegram.
*   **High Performance:** Built on an asynchronous architecture for fast responses.

**Links**:
- [GitHub Repository](https://github.com/LetsGoDude/Overseerr-Telegram-Bot)
- [Docker Hub](https://hub.docker.com/repository/docker/chimpanzeesweetrolls/overseerrrequestviatelegrambot/general)

---

## Installation

### Docker Installation (Without Compose)

1. **Pull the Docker Image**:

   ```bash
   docker pull chimpanzeesweetrolls/overseerrrequestviatelegrambot:latest
   ```

2. **Run the Container**:

   ```bash
   docker run -d --name overseerr-bot \
     -e TELEGRAM_TOKEN="your_telegram_token" \
     -e OVERSEERR_API_URL="http://your-overseerr-ip:5055/api/v1" \
     -e OVERSEERR_API_KEY="your_overseerr_api_key" \
     -e PASSWORD="your_password" \
     -v $(pwd)/data:/app/data \
     chimpanzeesweetrolls/overseerrrequestviatelegrambot:latest
   ```

> [!IMPORTANT]
> If you are upgrading from v3.x and have a custom `ENTRYPOINT` or `CMD` defined in your NAS/Docker settings, you **must** update it to run `python main.py` instead of the old script name.

### Docker Installation (With Compose)

1. **Create a** `docker-compose.yml` **File**:

   ```yaml
   version: '3.9'
   services:
     telegram-bot:
       image: chimpanzeesweetrolls/overseerrrequestviatelegrambot:latest
       container_name: overseerr-bot
       environment:
         OVERSEERR_API_URL: "http://your-overseerr-ip:5055/api/v1"
         OVERSEERR_API_KEY: "your_overseerr_api_key"
         TELEGRAM_TOKEN: "your_telegram_token"
         PASSWORD: "your_password"
       volumes:
         - ./data:/app/data
       restart: unless-stopped
   ```

2. **Run the Container**:

   ```bash
   docker-compose up -d
   ```

### Source Installation (Ubuntu/Linux)

1. **Clone the Repository**:

   ```bash
   git clone https://github.com/LetsGoDude/Overseerr-Telegram-Bot.git
   cd Overseerr-Telegram-Bot
   ```

2. **Install Python** (3.10+ required):

   ```bash
   sudo apt update
   sudo apt install python3 python3-pip
   ```

3. **Install Dependencies**:

   ```bash
   pip install -r requirements.txt
   ```

4. **Configure the Bot**:
   - Copy `config_template.py` to `config.py` and edit it with your credentials.

5. **Run the Bot**:

   ```bash
   python main.py
   ```

6. **Optional: Run as a Service (Systemd)**:
   
   Create `/etc/systemd/system/overseerr-bot.service`:

   ```ini
   [Unit]
   Description=Overseerr Telegram Bot
   After=network.target
   
   [Service]
   User=your_username
   WorkingDirectory=/path/to/Overseerr-Telegram-Bot
   ExecStart=/usr/bin/python3 main.py
   Restart=always
   
   [Install]
   WantedBy=multi-user.target
   ```

---

## Configuration

### bot_config.json

The bot creates a `bot_config.json` file in the `data/` directory. It stores runtime settings:

```json
{
  "group_mode": false,
  "send_startup_notification": true,
  "primary_chat_id": {
    "chat_id": null,
    "message_thread_id": null
  },
  "mode": "normal",
  "users": { ... }
}
```

- **send_startup_notification**: If `true`, the bot sends a "System Online" message to the admin on startup.
- **group_mode**: `true` restricts commands to a specific chat.

---

## Usage

### Commands

#### /start
Initializes the bot.
- **Private Chat**: Prompts for the password (if enabled).
- **Group Chat**: Displays a **"🔐 Enter Password Privately"** button. This allows users to authenticate securely without sharing the password with the whole group.
- **First Run**: The first user to run this becomes the Admin.

#### /check <title>
Searches for media.
- Example: `/check Inception`
- Returns status (Available/Requestable) and buttons to request 1080p/4K.
- **Smart Labeling**: If your Overseerr has only one server configured, the bot displays "Status" instead of "1080p" to avoid confusion regarding existing 4K content.

#### /settings
Opens the **Interactive Dashboard**.
- **User Actions**: Log in (Email/Plex), manage notifications.
- **Admin Actions**: Change modes, manage users, toggle system notifications.

---

### Authentication (Email & Plex)

The bot supports two login methods (selectable in `/settings`):

1.  **📧 Email / Password**:
    *   Enter your local Overseerr email and password directly in the chat.
2.  **▶️ Plex Account**:
    *   Select "Plex Account".
    *   The bot generates a secure authentication link (`plex.tv/link`).
    *   Sign in with your Plex account in the browser.
    *   Click "✅ I have logged in" in the bot to confirm.

---

### Group Mode (Smart Auth)

Group Mode restricts the bot to a specific group chat, perfect for shared servers.

**How it works in v4.0.0:**
1.  **Enable**: Admin enables "Group Mode" in `/settings`.
2.  **Link**: Admin types `/start` in the desired group.
3.  **New User Flow**:
    *   A new user types `/start` (or tries to request something) in the group.
    *   The bot sends a temporary button: **[🔐 Enter Password Privately]**.
    *   The user clicks it, enters the password in a private chat with the bot.
    *   The bot confirms access and automatically posts in the group: *"👋 User is now authorized!"*.

> [!TIP]
> You do **not** need to disable Telegram's "Group Privacy Mode" via BotFather anymore. The Smart Auth flow handles everything securely.

---

### User Management

Admins can manage Telegram users via `/settings` -> **User Management**.
*   **Block/Unblock**: Prevent users from using the bot.
*   **Promote/Demote**: Grant admin rights to other users.
*   **List**: See a paginated list of all authorized Telegram users.

### Notification Management

Users can customize their notifications via `/settings` -> **Notification Settings**.
*   *Prerequisite*: You must be logged in (Normal/Shared Mode) or have a user selected (API Mode).
*   **Toggle**: Enable or disable Overseerr notifications (Requests, Available, etc.).
*   **Silent Mode**: Receive notifications without sound.

### Issue Reporting

When checking a media title (`/check`), you can click **"🛠 Report Issue"**.
*   Select the type (Video, Audio, Subtitle, Other).
*   Type a description.
*   The issue is submitted to Overseerr under your account name.

---

## Operation Modes

Switch modes via `/settings` (Admin only).

1.  **🌟 Normal Mode** (Default):
    *   Every user logs in individually (Email or Plex).
    *   Requests are tracked to the specific user.
    *   Best for: Public bots or multi-user households where everyone has their own Overseerr account.

2.  **🔑 API Mode**:
    *   No login required for users.
    *   Users select an existing Overseerr user from a list.
    *   Requests use the Admin API Key (auto-approved).
    *   Best for: Trusted groups where individual logins are too complicated.

3.  **👥 Shared Mode**:
    *   The Admin logs in **once** (Email or Plex).
    *   All Telegram users share this single session cookie.
    *   Best for: Families sharing a single "Family" media account.

---

## Troubleshooting

### Bot doesn't respond in Group Chat
*   The bot might be waiting for authentication. Check if it sent a "Enter Password Privately" button.
*   Ensure **Group Mode** is enabled and the correct group is set as primary (Admin must type `/start` in the group).

### "Connection Refused" in Docker
*   If Overseerr runs on the host machine, you cannot use `localhost` inside Docker. Use the host's IP address (e.g., `192.168.1.x`).

### "Status: Unknown" instead of "1080p"
*   This is a feature, not a bug. If you have not configured a separate 4K server in Overseerr, the bot labels the status generic ("Status") because the file could be 4K even on a "standard" server.

---

## Contributing

Contributions are welcome! Please open a Pull Request on the `develop` branch.

1. Fork the repo.
2. Create a feature branch (`git checkout -b feature/amazing-feature`).
3. Commit your changes.
4. Push to the branch.
5. Open a PR.

---

## FAQ

- **What if I forget the bot password?**
  The password is defined in your `docker-compose.yml` or `config.py`. You can change it there and restart the bot.

- **Can I run this on a Raspberry Pi?**
  Yes, the Docker image supports ARM64/v7 architectures.

- **Why are notifications sent to the Admin in API Mode?**
  In API Mode, requests are technically made by the Admin's API Key. However, issue reports include the name of the selected user in the description.

---

Built with ❤️ for media enthusiasts!