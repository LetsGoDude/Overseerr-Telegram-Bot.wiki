# Overseerr Telegram Bot Wiki

Welcome to the Overseerr Telegram Bot Wiki! This comprehensive guide covers everything you need to know about setting up, configuring, using, and troubleshooting the bot. The bot enables seamless interaction with your Overseerr media management server from Telegram, offering features like media search, title requests, issue reporting, notification management, and user administration.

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
  - [Group Mode](#group-mode)
  - [User Management](#user-management)
  - [Notification Management](#notification-management)
  - [Issue Reporting](#issue-reporting)
- [Operation Modes](#operation-modes)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [FAQ](#faq)

---

## Home

The **Overseerr Telegram Bot** integrates with your Overseerr server to provide a powerful Telegram-based interface for managing your media library. Key features include searching for movies and TV shows, requesting new titles, reporting issues, customizing notifications, and managing users, all within a secure and flexible framework. The bot supports multiple operation modes (Normal, API, Shared) and Group Mode for collaborative use, making it ideal for both individual and group environments.

This wiki provides detailed instructions on:

- Installation (Docker, Docker Compose, source, NAS)
- Configuration (`config.py`, `bot_config.json`)
- Usage (commands, group mode, user management)
- Operation modes and their use cases
- Troubleshooting common issues
- Contributing to the project

**Links**:
- [GitHub Repository](https://github.com/LetsGoDude/OverseerrRequestViaTelegramBot)
- [Docker Hub](https://hub.docker.com/repository/docker/chimpanzeesweetrolls/overseerrrequestviatelegrambot/general)

---

## Installation

This section covers installing the Overseerr Telegram Bot using Docker (with or without Compose), source installation on Ubuntu (or similar Linux systems), or on a NAS system.
Also check out [Configuration](#configuration) for additional information.

### Docker Installation (Without Compose)

1. **Pull the Docker Image**:

   ```bash
   docker pull chimpanzeesweetrolls/overseerrrequestviatelegrambot:latest
   ```

2. **Create a** `.env` **File**:

   ```env
   TELEGRAM_TOKEN=your_telegram_bot_token
   OVERSEERR_API_URL=https://your-overseerr-instance/api/v1
   OVERSEERR_API_KEY=your_overseerr_api_key
   PASSWORD=your_password  # Optional, leave empty for no password
   ```

3. **Run the Container**:

   ```bash
   docker run -d --name overseerr-telegram-bot \
     --env-file .env \
     -v /path/to/data:/app/data \
     chimpanzeesweetrolls/overseerrrequestviatelegrambot:latest
   ```

   - Replace `/path/to/data` with a local directory to persist `bot_config.json` and session files.
   - The `-v` flag ensures configuration persistence across container restarts.

4. **Verify**:

   Check the container logs to ensure the bot starts correctly:

   ```bash
   docker logs overseerr-telegram-bot
   ```

> [!NOTE]
> Ensure your Overseerr instance is accessible from the Docker container (e.g., use the correct IP or domain in `OVERSEERR_API_URL`).

### Docker Installation (With Compose)

1. **Create a** `docker-compose.yml` **File**:

   ```yaml
   version: '3.8'
   services:
     overseerr-telegram-bot:
       image: chimpanzeesweetrolls/overseerrrequestviatelegrambot:latest
       container_name: overseerr-telegram-bot
       env_file:
         - .env
       volumes:
         - /path/to/data:/app/data
       restart: unless-stopped
   ```

   - Replace `/path/to/data` with a local directory for persistent storage.

2. **Create a** `.env` **File**:

   ```env
   TELEGRAM_TOKEN=your_telegram_bot_token
   OVERSEERR_API_URL=https://your-overseerr-instance/api/v1
   OVERSEERR_API_KEY=your_overseerr_api_key
   PASSWORD=your_password  # Optional, leave empty for no password
   ```

3. **Run the Container**:

   ```bash
   docker-compose up -d
   ```

4. **Verify**:

   Check the logs to ensure the bot is running:

   ```bash
   docker-compose logs overseerr-telegram-bot
   ```

> [!TIP]
> Use `restart: unless-stopped` in `docker-compose.yml` to automatically restart the container unless manually stopped.

### Source Installation (Ubuntu/Linux)

1. **Clone the Repository**:

   ```bash
   git clone https://github.com/LetsGoDude/OverseerrRequestViaTelegramBot.git
   cd OverseerrRequestViaTelegramBot
   ```

2. **Install Python** (3.10+ recommended, 3.9 should work):

   ```bash
   sudo apt update
   sudo apt install python3 python3-pip
   ```

3. **Install Dependencies**:

   ```bash
   pip install -r requirements.txt
   ```

4. **Configure the Bot**:

   - Copy `config_template.py` to `config.py`:

     ```bash
     cp config_template.py config.py
     ```

   - Edit `config.py`:

     ```python
     # config.py
     OVERSEERR_API_URL = 'http://YOUR_IP_ADDRESS:5055/api/v1'
     OVERSEERR_API_KEY = 'YOUR_OVERSEERR_API_KEY'
     TELEGRAM_TOKEN = 'YOUR_TELEGRAM_TOKEN'
     PASSWORD = 'your_password'  # or '' for no password
     ```

5. **Run the Bot**:

   ```bash
   python telegram_overseerr_bot.py
   ```

6. **Optional: Run as a Service**:

   Create a systemd service to run the bot automatically:

   ```bash
   sudo nano /etc/systemd/system/overseerr-telegram-bot.service
   ```

   Add:

   ```ini
   [Unit]
   Description=Overseerr Telegram Bot
   After=network.target
   
   [Service]
   User=your_username
   WorkingDirectory=/path/to/OverseerrRequestViaTelegramBot
   ExecStart=/usr/bin/python3 telegram_overseerr_bot.py
   Restart=always
   
   [Install]
   WantedBy=multi-user.target
   ```

   Enable and start the service:

   ```bash
   sudo systemctl enable overseerr-telegram-bot
   sudo systemctl start overseerr-telegram-bot
   ```

### NAS Container Setup

This section provides instructions for setting up the Overseerr Telegram Bot on NAS systems like Synology or QNAP using their container management interfaces (e.g., Docker in Synology DSM). Follow these steps to configure the bot container and ensure proper operation.

#### QNAP Container Station Setup

1. **Search for Image**:

   ![Docker UI](https://github.com/user-attachments/assets/2fa3d40f-5be4-45b7-b61c-b3b8645340a4)

2. :

   ![Image Search](https://github.com/user-attachments/assets/79601018-ed27-41b9-87e1-69a5b9cd0f1b)

3. **Configure Environment Variables**:
   - In the “Environment” tab, add the following variables:
     - `TELEGRAM_TOKEN`: Your Telegram bot token from BotFather.
     - `OVERSEERR_API_URL`: Your Overseerr instance URL (e.g., `http://192.168.1.100:5055/api/v1`).
     - `OVERSEERR_API_KEY`: Your Overseerr API key from settings.
     - `PASSWORD`: Optional password (leave empty for no password).

   ![Launch Container](https://github.com/user-attachments/assets/9528cec9-a2e8-4e44-a710-39e002fa084b)

4. :

   ![Environment Variables](https://github.com/user-attachments/assets/88979017-e7a0-4877-b288-6044e52e2352)

5. 

   ![Volume Setup](https://github.com/user-attachments/assets/612827f4-50c1-4ac8-8819-a083906eaa82)

6. :

   ![Network Settings](https://github.com/user-attachments/assets/35330e3d-a9a6-484a-9fda-3edb36aa59d9)

7. :

   ![Apply Settings](https://github.com/user-attachments/assets/a35b5b52-b1ef-48dd-973d-3292c348a0ca)

8. :

   ![Container Status](https://github.com/user-attachments/assets/b9d5a621-28f4-43d5-b78c-73178fe883fe)

9. :

   ![Bot Test](https://github.com/user-attachments/assets/dd2c98bc-7028-49b5-aa19-33e0d8c13939)

#### Additional Notes for NAS
- **Synology or Other NAS**: The steps are similar in QNAP’s Container Station or other NAS systems. Search for the image, configure environment variables, and map a volume for `/app/data`. Refer to your NAS documentation for specifics.
- **Resource Requirements**: The bot consumes only a few resources and should run almost everywhere.
- **Network Access**: If Overseerr runs on a different device, ensure the NAS can reach it (e.g., via IP or domain). Use `http://` or `https://` as needed.
- **Updates**: To update the bot, stop the container, pull the latest image, and restart the container. Your `bot_config.json` is preserved in the mounted volume.

> [!NOTE]
> Ensure Docker is installed on your NAS and the Overseerr instance is reachable from the NAS network.

---

## Configuration

The bot requires configuration via `config.py` (source installation) or environment variables (Docker), and it uses a `bot_config.json` file for runtime settings.

### config.py (Source Installation)

Copy `config_template.py` to `config.py` and update:

```python
# config.py
OVERSEERR_API_URL = 'http://YOUR_IP_ADDRESS:5055/api/v1'
OVERSEERR_API_KEY = 'YOUR_OVERSEERR_API_KEY'
TELEGRAM_TOKEN = 'YOUR_TELEGRAM_TOKEN'
PASSWORD = 'your_password'  # or '' for no password
```

- **OVERSEERR_API_URL**: The URL of your Overseerr instance (e.g., `http://192.168.1.100:5055/api/v1`).
- **OVERSEERR_API_KEY**: Found in Overseerr’s settings under API keys.
- **TELEGRAM_TOKEN**: Obtained from BotFather on Telegram.
- **PASSWORD**: Optional password to restrict bot access. Set to `''` for no password.

### Environment Variables (Docker)

For Docker, set the same variables in a `.env` file:

```env
TELEGRAM_TOKEN=your_telegram_bot_token
OVERSEERR_API_URL=https://your-overseerr-instance/api/v1
OVERSEERR_API_KEY=your_overseerr_api_key
PASSWORD=your_password
```

### bot_config.json

The bot creates a `bot_config.json` file in the `data/` directory to store runtime settings, including user management and Group Mode:

```json
{
  "group_mode": false,
  "primary_chat_id": {
    "chat_id": null,
    "message_thread_id": null
  },
  "mode": "normal",
  "users": {
    "123456789": {
      "username": "AdminUser",
      "is_authorized": true,
      "is_blocked": false,
      "is_admin": true,
      "created_at": "2025-04-20T12:00:00Z"
    }
  }
}
```

- **group_mode**: `true` to restrict commands to a specific chat/thread.
- **primary_chat_id**: The chat/thread ID for Group Mode.
- **mode**: The operation mode (`normal`, `api`, `shared`).
- **users**: Lists Telegram users (not Overseerr users) with their status (authorized, blocked, admin).

> [!TIP]
> Back up `bot_config.json` before upgrading the bot to preserve user and mode settings.

---

## Usage

This section explains how to use the bot’s commands and features in detail, including Group Mode and user management.

### Commands

#### /start

- **Description**: Initializes the bot, displaying a welcome message with the bot’s version and prompting for a password (if enabled). The first user to run `/start` becomes an admin if no admins exist.
- **Usage**: `/start`
- **Behavior**:
  - Prompts for a password if set in `config.py` or `.env`.
  - In Group Mode, sets the current chat/thread as the primary chat (`primary_chat_id`) if run in a group.
  - Guides users to log in (Normal Mode), select a user (API Mode), or rely on the shared account (Shared Mode).
- **Example**:
  - User runs `/start`, enters the password (if enabled), and is prompted to log in with Overseerr credentials (Normal Mode).

#### /check <title>

- **Description**: Searches Overseerr for movies or TV shows and returns a paginated list with detailed results.
- **Usage**: `/check <title>`
- **Behavior**:
  - Displays title, availability (e.g., 1080p available, 4K requestable), and request status (e.g., pending, approved).
  - Offers options to request missing formats (HD, 4K) or report issues (video, audio, subtitles, other) for existing media.
  - Respects Overseerr’s language settings for titles and descriptions.
- **Example**:
  - `/check The Matrix` returns a list of results, showing 1080p is available, 4K is requestable, with buttons to request 4K or report a video issue.

#### /settings

- **Description**: Opens an interactive menu to manage Overseerr accounts, notifications, and admin controls.
- **Usage**: `/settings`
- **Behavior**:
  - **For Users**:
    - Normal Mode: Log in with Overseerr credentials (email/password) or log out.
    - API Mode: Select an Overseerr user from a list.
    - Shared Mode: View the shared account status (set by the admin).
    - Manage notifications (enable/disable, silent mode) after selecting an Overseerr user.
  - **For Admins**:
    - Change operation mode (Normal, API, Shared).
    - Toggle Group Mode to restrict bot usage to a specific chat/thread.
    - Manage Telegram users (authorize, block, promote to admin, create new users).
    - Paginated user list for easy management.
- **Example**:
  - User runs `/settings`, logs in with Overseerr credentials, and enables silent notifications.
  - Admin runs `/settings`, switches to API Mode, and blocks a Telegram user.

### Group Mode

Group Mode restricts bot interactions to a designated Telegram group or thread, ideal for collaborative media management (e.g., family or friend groups sharing a Plex server).

#### Setup

1. **Ensure the Bot is in the Group**:
   - Add the bot to your Telegram group as a member (e.g., via the group’s “Add Member” option).
   - The bot must have permission to read, delete and send messages in the group. (Make the bot an admin in the group; that's the easiest way)
   - **Turn off 'Group Privacy' in Bot Settings if the bot is password protected. ([Here's why](https://github.com/LetsGoDude/OverseerrRequestViaTelegramBot/issues/32))**
      - Open a chat with @Botfather.
      - Send /mybots and select your bot.
      - Go to Bot Settings -> Group Privacy.
      - Select Turn off.


2. **Activate Group Mode**:
   - An admin runs `/settings` and selects “Toggle Group Mode” to enable it.
   - This sets `group_mode: true` in `bot_config.json`.

3. **Set the Primary Chat**:
   - Run `/start` in the desired group or thread to set it as the primary chat.
   - The bot stores the group’s `chat_id` and `message_thread_id` (if applicable) in `bot_config.json` under `primary_chat_id`.
   - Example: `/start` in a family group sets that group as the primary chat.

4. **Usage**:
   - Once activated, the bot only responds to commands (`/start`, `/check`, `/settings`) in the primary chat or thread.
   - Notifications (e.g., “Toy Story is available”) are sent to the primary chat, visible to all group members.
   - Commands sent in other chats (e.g., private messages or other groups) are ignored unless Group Mode is disabled.
   - Admins can still write in their private chat with the bot.

#### Example
- **Scenario**: A family uses a Telegram group to manage their Plex server.
- **Steps**:
  - Add the bot to the “Family Plex” group.
  - Admin runs `/settings`, enables Group Mode.
  - Admin runs `/start` in the “Family Plex” group to set it as the primary chat.
  - Family member runs `/check Toy Story`, and the bot responds in the group with availability and request options.
- **Result**: All interactions are centralized in the group, keeping communication organized.

#### Troubleshooting
- If the bot doesn’t respond in the group, ensure:
  - The bot is a group member with message permissions.
  - Group Mode is enabled (`group_mode: true` in `bot_config.json`).
  - The correct group is set as the primary chat (check `primary_chat_id`).
- To disable Group Mode, an admin uses `/settings` to toggle it off.

> [!TIP]
> Use Group Mode for shared environments to keep all media requests and notifications in one place.

### User Management

The bot’s user management system handles Telegram users, not Overseerr users. It allows admins to control who can interact with the bot by authorizing, blocking, or promoting Telegram accounts.

#### Features
- **List Telegram Users**: Admins can view a paginated list of all Telegram users who have interacted with the bot, stored in `bot_config.json` under `users`.
- **Authorize Users**: Allow a Telegram user to access the bot’s commands.
- **Block Users**: Prevent a Telegram user from interacting with the bot (e.g., to restrict unauthorized access).
- **Promote to Admin**: Grant admin privileges to a Telegram user, enabling them to manage modes, Group Mode, and other users.
- **Create New Users**: Admins can create new Overseerr users (email/username) via `/settings`, but this is separate from Telegram user management.
- **Status Tracking**: Each Telegram user has a status (`is_authorized`, `is_blocked`, `is_admin`) in `bot_config.json`.

#### How It Works
- When a user runs `/start` for the first time, their Telegram ID and username are added to `bot_config.json`.
- The first user to run `/start` becomes an admin (`is_admin: true`) if no admins exist.
- Admins use `/settings` to manage users:
  - Select “Manage Users” to view the list.
  - Choose a user and perform actions (authorize, block, promote, etc.).
- Blocked users cannot run any commands, even if they have Overseerr credentials.

#### Example
- **Scenario**: An admin wants to block a Telegram user (@BadUser) who’s spamming `/check`.
- **Steps**:
  - Admin runs `/settings` and selects “Manage Users”.
  - Finds @BadUser in the paginated list.
  - Selects “Block User” to set `is_blocked: true` in `bot_config.json`.
- **Result**: @BadUser can no longer interact with the bot, while other users are unaffected.

#### Notes
- Telegram user management is independent of Overseerr accounts:
- To unblock or demote a user, use the same “Manage Users” menu in `/settings`.

> [!NOTE]
> User management only affects Telegram accounts’ access to the bot, not their Overseerr accounts or permissions.

### Notification Management

- **Access**: Via `/settings` after selecting an Overseerr user.
- **Options**:
  - Enable/disable notifications for Overseerr events (e.g., request approvals, media availability).
  - Silent mode to receive notifications without sound (ideal for nighttime).
- **Behavior**:
  - In Shared Mode, only admins configure notifications for the shared account, applying to all users.
  - Notifications are sent to the primary chat in Group Mode or to individual users otherwise.
- **Example**:
  - Enable notifications to receive a message when "The Witcher" becomes available, or set silent mode for nighttime updates.

### Issue Reporting

- **Access**: From `/check` results, select “Report Issue” for a title.
- **Options**: Choose issue type (video, audio, subtitles, other) and provide a description.
- **Behavior**:
  - Reports are submitted to Overseerr, attributed based on the mode:
    - Normal Mode: Individual user’s account.
    - API Mode: Admin’s account (due to API key usage).
    - Shared Mode: Shared account.
- **Example**:
  - Report a video glitch for "The Matrix" by selecting “Video” and describing the issue (e.g., “Pixelation during action scenes”).

---

## Operation Modes

The bot supports three operation modes, configurable by admins via `/settings`, each suited to different use cases:

### Normal Mode

- **Description**: Users log in with individual Overseerr credentials (email and password).
- **Behavior**:
  - Requests and issue reports are tied to each user’s Overseerr account.
  - Users manage their own notifications and settings.
  - Respects Overseerr permissions (e.g., 4K request limits).
- **Use Case**: Ideal for users with personal Overseerr accounts who want full control.
- **Example**:
  - User logs in with their Overseerr email/password, requests "Inception" in 4K, and receives a notification when it’s available.

### API Mode

- **Description**: Users select an existing Overseerr user from a list without credentials, using the Overseerr API key.
- **Behavior**:
  - Simplifies access for users without Overseerr accounts.
  - Requests are auto-approved by Overseerr.
  - Issue reports are attributed to the admin’s account.
  - Limited to permissions of the selected Overseerr user.
- **Use Case**: Best for quick access in environments where users don’t have Overseerr accounts.
- **Example**:
  - User selects “Guest” from the user list, requests "Stranger Things" in 1080p, and the request is auto-approved.

### Shared Mode

- **Description**: All users share a single Overseerr account configured by the admin.
- **Behavior**:
  - Admin logs in once, and all requests/reports use this account.
  - Notifications are sent to a common Telegram chat (or primary chat in Group Mode).
  - Simplifies group usage but limits individual control.
- **Use Case**: Perfect for small groups (e.g., families) sharing a media server.
- **Example**:
  - Admin sets up a shared account, users request "Toy Story" via `/check`, and all notifications go to the family group chat.

> [!NOTE]
> Choose the operation mode that best fits your setup. You can switch modes anytime via `/settings`.

---

## Troubleshooting

This section covers common issues and their solutions.

### Bot Doesn’t Respond

- **Cause**: Incorrect `TELEGRAM_TOKEN`, network issues, or bot is not running.
- **Solution**:
  - Verify `TELEGRAM_TOKEN` in `config.py` or `.env` (get a new token from BotFather if needed).
  - Check logs (`docker logs overseerr-telegram-bot` or console output).
  - Ensure the bot is running (`docker ps` or `systemctl status overseerr-telegram-bot`).

### Cannot Connect to Overseerr

- **Cause**: Invalid `OVERSEERR_API_URL` or `OVERSEERR_API_KEY`.
- **Solution**:
  - Confirm `OVERSEERR_API_URL` (e.g., `http://192.168.1.100:5055/api/v1`) is accessible from the bot’s host.
  - Verify `OVERSEERR_API_KEY` in Overseerr’s settings.
  - Test connectivity: `curl <OVERSEERR_API_URL>`.

### “Manage Notifications” Missing in /settings

- **Cause**: No Overseerr user selected.
- **Solution**:
  - Use `/settings` to log in (Normal Mode), select a user (API Mode), or ensure the admin has logged in (Shared Mode).
  - The button appears only after user selection.

### Cannot Request 4K Titles

- **Cause**: Overseerr permissions restrict 4K requests.
- **Solution**:
  - Normal Mode: Check the user’s permissions in Overseerr.
  - API Mode: Ensure the selected user has 4K permissions.
  - Shared Mode: Verify the shared account’s permissions.
  - Update permissions in Overseerr’s user settings.

### Group Mode Not Working

- **Cause**: Group Mode not enabled, bot not in group, or primary chat not set.
- **Solution**:
  - Ensure the bot is a member of the group with message permissions.
  - Admin: Enable Group Mode via `/settings`.
  - Run `/start` in the desired group/thread to set it as the primary chat.
  - Check `bot_config.json` for `group_mode: true` and valid `primary_chat_id`.

> [!TIP]
> Always check logs in the `data/` directory or console for detailed error messages.

---

## Contributing

Contributions are welcome! To contribute:

1. Fork the repository: `https://github.com/LetsGoDude/OverseerrRequestViaTelegramBot`.
2. Create a feature branch:

   ```bash
   git checkout -b feature/your-feature
   ```

3. Commit your changes:

   ```bash
   git commit -m "Add your feature"
   ```

4. Push to the branch:

   ```bash
   git push origin feature/your-feature
   ```

5. Open a pull request on GitHub.

**Guidelines**:
- Include tests for new features.
- Update documentation (README, Wiki) if needed.
- Describe changes clearly in the pull request.

> [!NOTE]
> Contact maintainers via GitHub issues for questions or to discuss major changes.

---

## FAQ

- **How do I get a Telegram bot token?**  
  Create a bot via [BotFather](https://t.me/BotFather) on Telegram. Follow the instructions to receive a token and add it to `config.py` or `.env`.

- **Can I use the bot without Overseerr credentials?**  
  Yes, in API Mode (select a user without credentials) or Shared Mode (use the admin’s shared account). Normal Mode requires credentials.

- **Why are notifications sent to the wrong chat?**  
  In Group Mode, notifications go to the primary chat (`primary_chat_id`). Disable Group Mode or change the primary chat via `/start` in the desired group.

- **How do I reset the bot’s configuration?**  
  Stop the bot, delete the `data/` directory and restart. Reconfigure settings via `/settings`.

- **What if my Overseerr instance uses HTTPS?**  
  Update `OVERSEERR_API_URL` to use `https://` (e.g., `https://overseerr.example.com/api/v1`). Ensure the certificate is valid or configure the bot to accept self-signed certificates (advanced setup).

---

Built with :heart: for media enthusiasts!