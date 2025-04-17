# Documentation for Overseerr Telegram Bot

This comprehensive documentation covers everything you need to set up, configure, and operate the **Overseerr Telegram Bot**. It includes creating a Telegram bot, obtaining an Overseerr API key, installing the bot on Ubuntu or using Docker (with or without Docker Compose), configuring settings, testing functionality, and running it as a service. Additionally, it provides detailed guidance on using the bot, including available commands, user and admin operations, operation modes, and troubleshooting. The bot’s source code is available on GitHub: [OverseerrRequestViaTelegramBot](https://github.com/LetsGoDude/OverseerrRequestViaTelegramBot). The Docker image is hosted on Docker Hub: [chimpanzeesweetrolls/overseerrrequestviatelegrambot](https://hub.docker.com/repository/docker/chimpanzeesweetrolls/overseerrrequestviatelegrambot/general).

## Table of Contents

1. [Overview](#1-overview)
2. [Create a Telegram Bot](#2-create-a-telegram-bot)
3. [Obtain the Overseerr API Key](#3-obtain-the-overseerr-api-key)
4. [Installation on Ubuntu](#4-installation-on-ubuntu)
   - [4.1 Preparation](#41-preparation)
   - [4.2 Configuration](#42-configuration)
   - [4.3 Test the Bot](#43-test-the-bot)
   - [4.4 Set Up as a Systemd Service](#44-set-up-as-a-systemd-service)
5. [Installation with Docker](#5-installation-with-docker)
   - [5.1 Using Docker Compose](#51-using-docker-compose)
   - [5.2 Without Docker Compose](#52-without-docker-compose)
   - [5.3 NAS QNAP](#53-nas-qnap)
6. [Bot Configuration](#6-bot-configuration)
   - [6.1 Operation Modes](#61-operation-modes)
   - [6.2 Password Protection](#62-password-protection)
   - [6.3 Data Persistence](#63-data-persistence)
7. [Using the Bot](#7-using-the-bot)
   - [7.1 Starting the Bot](#71-starting-the-bot)
   - [7.2 User Commands](#72-user-commands)
   - [7.3 Admin Commands](#73-admin-commands)
   - [7.4 Notifications](#74-notifications)
8. [Testing the Bot](#8-testing-the-bot)
9. [Monitoring and Maintenance](#9-monitoring-and-maintenance)
   - [9.1 Viewing Logs](#91-viewing-logs)
   - [9.2 Restarting the Bot](#92-restarting-the-bot)
   - [9.3 Stopping the Bot](#93-stopping-the-bot)
   - [9.4 Updating the Bot](#94-updating-the-bot)
10. [Troubleshooting](#10-troubleshooting)
11. [Additional Notes](#11-additional-notes)

---

## 1. Overview

The Overseerr Telegram Bot allows users to interact with an Overseerr instance via Telegram to request movies and TV shows, check media availability, and manage settings. It supports multiple operation modes (Normal, API, Shared), password protection, and Telegram notifications for request updates. Admins can manage users and configure the bot’s behavior, while regular users can search for and request media seamlessly. This documentation ensures you can set up and use the bot effectively, whether you’re a server administrator or an end user.

---

## 2. Create a Telegram Bot

1. **Open Telegram and Find BotFather**  
   - BotFather is Telegram’s official bot for creating new bots. Open Telegram and search for `@BotFather`.

2. **Start a Conversation**  
   - Send the `/start` command to view available commands.

3. **Create a New Bot**  
   - Send `/newbot` and follow the prompts:  
     - Enter a name for your bot (e.g., `OverseerrBot`).  
     - Choose a username ending in `Bot` (e.g., `@OverseerrRequestBot`).

4. **Save the Bot Token**  
   - BotFather will provide a **Bot Token**, e.g., `123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11`.  
   - Store this token securely, as it will be used in the `config.py` file or Docker environment variables.

---

## 3. Obtain the Overseerr API Key

1. **Log in to Overseerr**  
   - Open your Overseerr instance in a browser (e.g., `http://your-ip:5055`) and log in as an administrator.

2. **Navigate to API Settings**  
   - Go to **Settings** > **API** (or a similar section, depending on your Overseerr version).

3. **Generate an API Key**  
   - Click **Generate API Key** to create a new key.

4. **Save the API Key**  
   - Copy the generated key (e.g., `abcd1234efgh5678ijkl9012`) and keep it secure. You’ll need it for configuration.

---

## 4. Installation on Ubuntu

This section explains how to install and configure the bot on an Ubuntu system, including setting it up as a service for continuous operation.

### 4.1 Preparation

1. **Update the System**  
   ```bash
   sudo apt update && sudo apt upgrade -y
   ```

2. **Install Prerequisites**  
   - The bot requires Python 3.8+ and pip. Install them with:

     ```bash
     sudo apt install python3 python3-pip git -y
     ```

3. **Clone the Repository**  
   - Download the bot’s source code from GitHub:

     ```bash
     git clone https://github.com/LetsGoDude/OverseerrRequestViaTelegramBot.git
     cd OverseerrRequestViaTelegramBot
     ```

4. **Install Python Dependencies**  
   - Install the required Python packages listed in `requirements.txt`:

     ```bash
     pip3 install -r requirements.txt
     ```

### 4.2 Configuration

1. **Create the `config.py` File**  
   - Copy the example configuration file to use as a template:

     ```bash
     cp config_template.py config.py
     ```

2. **Edit the `config.py` File**  
   - Open `config.py` with a text editor (e.g., `nano config.py`) and update the values:

     ```python
     # config.py
     
     OVERSEERR_API_URL = 'http://YOUR_IP_ADDRESS:5055/api/v1'  # Replace with your Overseerr URL
     OVERSEERR_API_KEY = 'YOUR_OVERSEERR_API_KEY'              # Replace with your API key
     TELEGRAM_TOKEN = 'YOUR_TELEGRAM_TOKEN'                    # Replace with your Telegram bot token
     
     # Access Control Configuration (Optional)
     # Set a password to protect access. If empty, no access control is applied.
     PASSWORD = "your-secure-password"  # or "" for no access control
     ```

   - **Customizations**:
     - Replace `YOUR_IP_ADDRESS` with your Overseerr instance’s IP address or domain (e.g., `192.168.1.100`).
     - Insert the Overseerr API key obtained in Step 3.
     - Insert the Telegram Bot Token from Step 2.
     - Optionally, set a `PASSWORD` to restrict bot access, or leave it as `""` to disable password protection.

### 4.3 Test the Bot

1. **Run the Bot Manually**  
   - Start the bot to verify it works:

     ```bash
     python3 telegram_overseerr_bot.py
     ```

2. **Test in Telegram**  
   - Open Telegram, find your bot (e.g., `@OverseerrRequestBot`), and send `/start`.  
   - If a password is set, enter it when prompted.  
   - Try commands like `/check Venom` to search for media or `/settings` to configure options.

3. **Stop the Test**  
   - Press `Ctrl+C` in the terminal to stop the bot.

### 4.4 Set Up as a Systemd Service

To ensure the bot runs continuously, configure it as a Systemd service.

1. **Create a Service File**  
   - Create a new Systemd service file:

     ```bash
     sudo nano /etc/systemd/system/overseerr-bot.service
     ```

2. **Add the Service Configuration**  
   - Paste the following content, replacing placeholders as needed:

     ```ini
     [Unit]
     Description=Overseerr Telegram Bot
     After=network.target
     
     [Service]
     ExecStartPre=/bin/sleep 10
     User=your_username  # Replace with your Ubuntu username
     WorkingDirectory=/path/to/OverseerrRequestViaTelegramBot  #e.g. /home/USERNAME/OverseerrRequestViaTelegramBot/telegram_overseerr_bot 
     ExecStart=/usr/bin/python3 telegram_overseerr_bot.py      #e.g. /home/USERNAME/OverseerrRequestViaTelegramBot
     Restart=always
     
     [Install]
     WantedBy=multi-user.target
     ```

   - Replace `your_username` with your Ubuntu username (e.g., `user`).  
   - Replace `/path/to/OverseerrRequestViaTelegramBot` with the full path to the cloned repository (e.g., `/home/user/OverseerrRequestViaTelegramBot`).

3. **Enable and Start the Service**  
   - Reload Systemd, enable the service to run on boot, and start it:

     ```bash
     sudo systemctl daemon-reload
     sudo systemctl enable overseerr-bot
     sudo systemctl start overseerr-bot
     ```

4. **Verify the Service**  
   - Check the service status to ensure it’s running:

     ```bash
     sudo systemctl status overseerr-bot
     ```

   - Look for `active (running)` in the output. If there are errors, check the logs with:

     ```bash
     sudo journalctl -u overseerr-bot -f
     ```

---

## 5. Installation with Docker

You can deploy the bot using Docker, either with Docker Compose for easier configuration or directly with a Docker command.

### 5.1 Using Docker Compose

1. **Clone the Repository**  
   - Download the source code (optional for Docker Compose, but useful for reference):

     ```bash
     git clone https://github.com/LetsGoDude/OverseerrRequestViaTelegramBot.git
     cd OverseerrRequestViaTelegramBot
     ```

2. **Create a `docker-compose.yml` File**  
   - Create a new file named `docker-compose.yml`:

     ```bash
     nano docker-compose.yml
     ```

   - Add the following configuration:

     ```yaml
     version: '3'
     services:
       overseerr-bot:
         image: chimpanzeesweetrolls/overseerrrequestviatelegrambot:latest
         container_name: overseerr-bot
         volumes:
           - ./data:/app/data
         environment:
           - OVERSEERR_API_URL=http://YOUR_IP_ADDRESS:5055/api/v1
           - OVERSEERR_API_KEY=YOUR_OVERSEERR_API_KEY
           - TELEGRAM_TOKEN=YOUR_TELEGRAM_TOKEN
           - PASSWORD=your-secure-password  # Optional, use empty string "" for no password
         restart: unless-stopped
     ```

3. **Customize Environment Variables**  
   - Replace the placeholders:

     - `YOUR_IP_ADDRESS`: Your Overseerr instance’s IP or domain (e.g., `192.168.1.100`).
     - `YOUR_OVERSEERR_API_KEY`: The API key from Step 3.
     - `YOUR_TELEGRAM_TOKEN`: The Telegram Bot Token from Step 2.
     - `PASSWORD`: Set a password or use `""` to disable it.

4. **Start the Container**  
   - Run the following command to start the bot in the background:

     ```bash
     docker-compose up -d
     ```

5. **Verify the Container**  
   - Check that the container is running:

     ```bash
     docker ps
     ```

   - View logs to troubleshoot any issues:

     ```bash
     docker logs overseerr-bot
     ```

### 5.2 Without Docker Compose

1. **Pull the Docker Image**  
   - Download the latest bot image from Docker Hub:

     ```bash
     docker pull chimpanzeesweetrolls/overseerrrequestviatelegrambot:latest
     ```

2. **Run the Container**  
   - Start the container with environment variables:

     ```bash
     docker run -d \
       --name overseerr-bot \
       -v $(pwd)/data:/app/data \
       -e OVERSEERR_API_URL=http://YOUR_IP_ADDRESS:5055/api/v1 \
       -e OVERSEERR_API_KEY=YOUR_OVERSEERR_API_KEY \
       -e TELEGRAM_TOKEN=YOUR_TELEGRAM_TOKEN \
       -e PASSWORD=your-secure-password \
       --restart unless-stopped \
       chimpanzeesweetrolls/overseerrrequestviatelegrambot:latest
     ```

3. **Customize Environment Variables**  
   - Replace the placeholders as described in the Docker Compose section.

4. **Verify the Container**  
   - Confirm the container is running:

     ```bash
     docker ps
     ```

   - Check logs for errors:

     ```bash
     docker logs overseerr-bot
     ```

### 5.3 NAS QNAP

![1](https://github.com/user-attachments/assets/2fa3d40f-5be4-45b7-b61c-b3b8645340a4)
![2](https://github.com/user-attachments/assets/79601018-ed27-41b9-87e1-69a5b9cd0f1b)
![3](https://github.com/user-attachments/assets/9528cec9-a2e8-4e44-a710-39e002fa084b)
![4](https://github.com/user-attachments/assets/88979017-e7a0-4877-b288-6044e52e2352)
![5](https://github.com/user-attachments/assets/612827f4-50c1-4ac8-8819-a083906eaa82)
![6](https://github.com/user-attachments/assets/35330e3d-a9a6-484a-9fda-3edb36aa59d9)
![7](https://github.com/user-attachments/assets/a35b5b52-b1ef-48dd-973d-3292c348a0ca)
![8](https://github.com/user-attachments/assets/b9d5a621-28f4-43d5-b78c-73178fe883fe)
![9](https://github.com/user-attachments/assets/dd2c98bc-7028-49b5-aa19-33e0d8c13939)

---

## 6. Bot Configuration

This section explains how to configure the bot’s behavior, including operation modes, password protection, and data storage.

### 6.1 Operation Modes

The bot supports three operation modes, configurable by the admin via the `/settings` command:

- **Normal Mode**:
  - Users must log in with their Overseerr credentials to request media.
  - Suitable for setups where individual user accounts are preferred.
  - Session data is stored in `normal_mode_sessions.json`.

- **API Mode**:
  - Uses the Overseerr API key for all requests, requiring no user logins.
  - Ideal for simple setups where authentication is handled by the bot.
  - No session data is stored for users.

- **Shared Mode**:
  - All requests are made using a single Overseerr account configured by the admin.
  - Useful for shared environments where users don’t need individual accounts.
  - Requires admin to set up the shared account via `/settings`.

To change modes:
1. As an admin, send `/settings` to the bot.
2. Select **Change Mode** and choose the desired mode.
3. Follow prompts to configure (e.g., set a shared account for Shared Mode).

### 6.2 Password Protection

- The `PASSWORD` setting in `config.py` (or Docker environment variables) restricts bot access.
- If set (e.g., `PASSWORD="my-secret"`), users must enter the password when sending `/start` for the first time.
- If empty (`PASSWORD=""`), no password is required, and anyone can use the bot.
- To update the password after setup:
  - For Ubuntu: Edit `config.py` and restart the service (`sudo systemctl restart overseerr-bot`).
  - For Docker: Update the `PASSWORD` environment variable and recreate the container.

### 6.3 Data Persistence

The bot stores configuration and session data in the `data/` directory with the following file paths:

- **`data/bot_config.json`**: Stores general bot settings, such as:
  - `group_mode`: Whether Group Mode is enabled.
  - `primary_chat_id`: The chat and thread ID for Group Mode.
  - `authorized_users`: List of Telegram user IDs authorized to use the bot (if password protection is enabled).
  - `mode`: The current operation mode (`normal`, `api`, or `shared`).
  - `admin_telegram_id`: The Telegram ID of the admin.
- **`data/api_mode_selections.json`**: For API Mode, stores the mapping of Telegram user IDs to their selected Overseerr user IDs and names.
- **`data/normal_mode_sessions.json`**: For Normal Mode, stores individual user sessions, including login credentials and session cookies.
- **`data/shared_mode_session.json`**: For Shared Mode, stores the single shared session (set by the admin) used by all users.

---

## 7. Using the Bot

This section details how to interact with the bot, including commands for users and admins, and how notifications work.

### 7.1 Starting the Bot

1. **Find the Bot**  
   - Open Telegram and search for your bot’s username (e.g., `@OverseerrRequestBot`).

2. **Send `/start`**  
   - Send `/start` to initialize the bot.  
   - If a password is configured, enter it when prompted.  
   - The bot will check its version against GitHub releases and notify you if an update is available.

3. **Admin Privileges**  
   - The first user to start the bot after setup becomes the admin.  
   - Admins can access additional commands (see [Admin Commands](#73-admin-commands)).

### 7.2 User Commands and Operation Modes

Users can interact with the bot using the following commands:

- `/start`: Initializes the bot, prompts for a password (if configured), and displays a welcome message with the bot's version, available commands, and a prompt to log in or select a user (depending on the mode).
- `/check <title>`: Searches Overseerr for movies or TV shows matching the provided title (e.g., `/check Venom`). Returns a paginated list of results with options to view details, request media (1080p, 4K, or both if permitted), or report issues (e.g., video, audio, subtitle, or other problems).
- `/settings`: Opens the settings menu, allowing users to manage their Overseerr account or notifications based on the bot's operation mode. In Shared Mode, only the admin can access this menu; regular users cannot modify settings and rely on the admin-configured shared account.

**Operation Modes**:

The bot operates in one of three modes, each defining how users authenticate and interact with Overseerr. The mode is set by the admin via the `/settings` menu and stored in `data/bot_config.json`. Below is a detailed explanation of each mode:

- **Normal Mode**:
  - **Overview**: Each user logs in with their individual Overseerr credentials (email and password) to authenticate requests. This mode ensures requests and issues are tied to the user's own Overseerr account, providing personalized access.
  - **Authentication**: Users access `/settings` to initiate login, entering their Overseerr email and password. The bot stores session cookies in `data/normal_mode_sessions.json` for each Telegram user ID, allowing seamless interaction until the session expires. If a session expires, the bot attempts to re-login automatically using stored credentials; if that fails, the user is prompted to log in again.
  - **Functionality**:
    - Users can request media (1080p or 4K, based on their Overseerr permissions) and report issues directly linked to their Overseerr account.
    - Notifications (e.g., request status, media availability) are sent to the user's Telegram chat, configurable via `/settings` (enable/disable or silent mode).
  - **Use Case**: Ideal for setups where users have their own Overseerr accounts and want direct control over their requests and notifications.
  - **Limitations**: Requires each user to have valid Overseerr credentials, increasing setup effort for new users.

- **API Mode**:
  - **Overview**: Users do not log in with credentials. Instead, they select an existing Overseerr user from a list via `/settings`, and the bot uses the Overseerr API key to process requests on behalf of the selected user. This mode simplifies access by removing the need for individual logins.
  - **Authentication**: No login is required. Users choose an Overseerr user (e.g., by display name or ID) from a paginated list fetched from Overseerr. The selection is stored in `data/api_mode_selections.json` and persists across bot restarts.
  - **Functionality**:
    - Requests (1080p or 4K, based on the selected user's permissions) are sent using the API key, automatically approved by Overseerr.
    - Issue reports are attributed to the admin’s Overseerr account (not the selected user), due to API key usage.
    - Users can manage notifications for the selected Overseerr user (enable/disable or silent mode) via `/settings`.
  - **Use Case**: Suitable for environments where users don’t have Overseerr accounts or login credentials, allowing quick access via a shared API key while still associating requests with specific Overseerr users.
  - **Limitations**:
    - Issue reports lack user-specific attribution (all go under the admin’s account).
    - Automatic request approval may bypass manual review processes in Overseerr.

- **Shared Mode**:
  - **Overview**: All users share a single Overseerr account, configured by the admin. The admin logs in once via `/settings`, and all requests and issues are processed through this shared account, streamlining access for groups. This mode is particularly useful for communities where individual accounts are unnecessary.
  - **Authentication**: Only the admin can log in or out via `/settings`, providing Overseerr credentials for the shared account. The session is stored in `data/shared_mode_session.json` and used globally. Regular users cannot access `/settings` or modify the shared account, relying entirely on the admin’s configuration.
  - **Functionality**:
    - Users can request media (1080p or 4K, based on the shared account’s permissions) and report issues, all attributed to the shared Overseerr account.
    - Notifications are managed by the admin for the shared account (enable/disable or silent mode) via `/settings`.
  - **Group Mode Integration**:
    - **Description**: When Group Mode is enabled (toggled by the admin via `/settings`), the bot restricts interactions to a specific Telegram chat or thread, defined by `primary_chat_id` in `data/bot_config.json`. This ensures all commands (`/start`, `/check`) and notifications are confined to the designated group or thread, preventing usage in unauthorized chats.
    - **Operation in Shared Mode**: Group Mode is particularly synergistic with Shared Mode, as it centralizes communication for all users sharing the same Overseerr account. For example, a family or friend group can use a single Telegram group chat to manage media requests, with notifications (e.g., “Venom is now available”) sent to that chat for everyone to see. The admin sets the `primary_chat_id` by running `/start` in the desired chat, and all subsequent interactions are routed there.
    - **Behavior**: If Group Mode is active, commands issued outside the primary chat or thread are ignored, and users are prompted to use the designated chat. This prevents fragmented interactions and keeps the shared experience cohesive. When Group Mode is disabled, users can interact with the bot in any chat (direct messages or groups), but notifications may still be sent to the admin-configured chat in Shared Mode.
    - **Use Case for Group Mode**: Ideal for collaborative environments like a shared media server where multiple users contribute to requests but want a unified communication channel. It reduces confusion by ensuring all bot activity (commands, responses, notifications) occurs in one place.
  - **Use Case for Shared Mode**: Best for small groups or communities (e.g., family, friends, or a small Plex server) where a single Overseerr account is sufficient, and users don’t need individual accounts. Group Mode enhances this by locking interactions to a specific chat, making it easier to manage group activities.
  - **Limitations**:
    - Only the admin can configure settings or log in/out, limiting user control.
    - All actions are tied to one Overseerr account, making it harder to track individual user activity.
    - In Group Mode, users must interact in the designated chat, which may feel restrictive if not properly communicated.

**Usage Notes**:

- There is no `/logout` or `/help` command. Logout is managed via `/settings` (admin-only in Shared Mode).
- In **Normal Mode**, users must log in before using `/check` or reporting issues.
- In **API Mode**, users must select an Overseerr user before using `/check` or managing notifications.
- In **Shared Mode**, regular users rely on the admin’s shared account and cannot access `/settings`. The admin must log in first to enable functionality. Group Mode, if enabled, restricts all interactions to the primary chat or thread.

![3 Settings - Change Mode](https://github.com/user-attachments/assets/940a1f09-05df-43de-9d8c-973fca9e08b4)


---

### 7.3 Admin Commands

Admins have access to additional commands for managing the bot and users:

- **`/settings` (Admin Options)**:
  - **Change Mode**: Switch between Normal, API, or Shared modes.
  - **Manage Users**: Add or remove users, assign admin privileges.
  - **Set Shared Account**: Configure the Overseerr account for Shared Mode.
  - **Reset Bot**: Clear all user data and sessions (use with caution).
- **`/adduser <TelegramID>`**: Adds a user by their Telegram ID, allowing them to access the bot.
- **`/removeuser <TelegramID>`**: Removes a user, revoking their access.
- **`/makeadmin <TelegramID>`**: Grants admin privileges to a user.
- **`/version`**: Displays the current bot version and checks for updates.

**How to Find Telegram IDs**:
- Ask users to send `/start` to the bot, then check the logs (`bot_config.json` or bot output) for their Telegram ID.
- Alternatively, use a Telegram bot like `@userinfobot` to get a user’s ID.

### 7.4 Notifications

- Users can manage their Telegram notification settings for their Overseerr account via the `/settings` menu (admin-only in Shared Mode).
- Available options include:
  - **Enable/Disable Notifications**: Turn Telegram notifications on or off.
  - **Silent Mode**: Toggle whether notifications are sent silently (without sound / notification).
- These settings are specific to each user's Overseerr account and managed through Overseerr's notification system.
- The bot sends updates via Telegram about:
  - Media request confirmations.
  - Availability updates (e.g., media is now available).
  - Errors or issues with requests.
- Admins (or users in Normal/API Modes) can adjust Telegram notification settings in Overseerr via the bot, while in Shared Mode, only the admin controls the shared account's settings.

---

## 8. Testing the Bot

1. **Ensure the Bot is Running**  
   - For Ubuntu: Verify the service is active (`sudo systemctl status overseerr-bot`).  
   - For Docker: Check the container status (`docker ps`).

2. **Open Telegram**  
   - Search for your bot (e.g., `@OverseerrRequestBot`).

3. **Start the Bot**  
   - Send `/start`. Enter the password if prompted.

4. **Test Commands**  
   - Use `/check <title>` to search for media (e.g., `/check Venom`).  
   - Use `/settings` to configure the bot (e.g., log in, select mode).  
   - As an admin, test `/adduser` or `/makeadmin` with a test Telegram ID.

5. **Verify Notifications**  
   - Request media and check if Telegram notifications are received (e.g., request confirmation).  
   - Ensure Overseerr’s notification settings include the Telegram agent.

6. **Check Logs**  
   - If issues arise, view logs to diagnose problems (see [Monitoring and Maintenance](#9-monitoring-and-maintenance)).

---

## 9. Monitoring and Maintenance

### 9.1 Viewing Logs

- **On Ubuntu**:
  ```bash
  sudo journalctl -u overseerr-bot -f
  ```
- **With Docker**:
  ```bash
  docker logs -f overseerr-bot
  ```
- Logs show bot activity, errors, and user interactions (e.g., command usage, API responses).

### 9.2 Restarting the Bot

- **On Ubuntu**:
  ```bash
  sudo systemctl restart overseerr-bot
  ```
- **With Docker**:
  ```bash
  docker restart overseerr-bot
  ```

### 9.3 Stopping the Bot

- **On Ubuntu**:
  ```bash
  sudo systemctl stop overseerr-bot
  ```
- **With Docker**:
  ```bash
  docker stop overseerr-bot
  ```

### 9.4 Updating the Bot

To update the Overseerr Telegram Bot, follow the process specific to your installation method: Ubuntu (source installation), standalone Docker, or Docker Compose. Each method ensures a seamless upgrade while preserving persistent data.

**With Ubuntu (Source Installation)**:

For users who installed the bot on Ubuntu by cloning the repository, updates are managed using Git to pull the latest code and rebuild dependencies.

1. **Navigate to the Bot’s Directory**:
   Open a terminal and change to the directory where the bot’s source code is located. If you cloned the repository from [https://github.com/LetsGoDude/OverseerrRequestViaTelegramBot/](https://github.com/LetsGoDude/OverseerrRequestViaTelegramBot/), this might be:

   ```bash
   cd ~/OverseerrRequestViaTelegramBot
   ```

   Adjust the path if you cloned it to a different location (e.g., `/home/user/OverseerrRequestViaTelegramBot`).

2. **Pull the Latest Code**:
   Fetch and merge the latest changes from the repository:

   ```bash
   git pull
   ```

3. **Update Dependencies**:
   Ensure all required Python dependencies are updated, as new versions may modify `requirements.txt`:

   ```bash
   pip install -r requirements.txt --upgrade
   ```

4. **Restart the Bot**:
   Stop the running bot process (e.g., if running with `python bot.py` or a process manager like `systemd` or `pm2`):

   - If running manually, press `Ctrl+C` to stop it.
   - If using `systemd`, stop the service:

     ```bash
     sudo systemctl stop overseerr-bot
     ```

   Restart the bot with the updated code:

     ```bash
     sudo systemctl daemon-reload
     sudo systemctl start overseerr-bot
     ```

   The `PASSWORD` variable is optional; set it to `<your_password>` for password protection or omit it if not needed.

5. **Verify the Update**:
   Check the bot’s logs to confirm the new version is running. For `systemd`:

   ```bash
   journalctl -u overseerr-bot -f
   ```

   Look for the version log (e.g., `Bot Version: 3.0.0 BUILD: 2025.04.09.230`). Alternatively, run `/start` in Telegram to see the welcome message with the updated version.

**With Docker (Standalone)**:

1. **Pull the Latest Image**:
   Download the latest version of the bot’s Docker image from your repository on Docker Hub:

   ```bash
   docker pull chimpanzeesweetrolls/overseerrrequestviatelegrambot:latest
   ```

   This fetches the `:latest` tag. If you’re using a specific version (e.g., `:3.0.0`), replace `:latest` with that tag.

2. **Stop and Remove the Current Container**:
   Stop and remove the running bot container:

   ```bash
   docker stop overseerr-bot
   docker rm overseerr-bot
   ```

   Replace `overseerr-bot` with your container’s name or ID (check with `docker ps -a`).

3. **Recreate the Container with the Updated Image**:
   Restart the container with the same `docker run` command used initially:

   ```bash
   docker run -d --name overseerr-bot \
     -v /path/to/host/data:/app/data \
     -e OVERSEERR_API_URL=<your-url> \
     -e OVERSEERR_API_KEY=<your-key> \
     -e TELEGRAM_TOKEN=<your-token> \
     -e PASSWORD=<your_password> \
     chimpanzeesweetrolls/overseerrrequestviatelegrambot:latest
   ```

   The `-v /path/to/host/data:/app/data` ensures persistent data is retained. The `-e PASSWORD=<your_password>` is optional for password protection. Verify the `/path/to/host/data` directory has correct permissions (e.g., `chmod -R 755 /path/to/host/data`).

4. **Verify the Update**:
   Check the logs:

   ```bash
   docker logs overseerr-bot
   ```

   Look for the version log or use `/start` in Telegram to confirm the updated version.

**With Docker Compose**:

1. **Pull the Latest Image**:
   Update the image with:

   ```bash
   docker-compose pull
   ```

   Ensure your `docker-compose.yml` includes:

   ```yaml
   version: '3'
   services:
     overseerr-bot:
       image: chimpanzeesweetrolls/overseerrrequestviatelegrambot:latest
       container_name: overseerr-bot
       volumes:
         - /path/to/host/data:/app/data
       environment:
         - OVERSEERR_API_URL=<your-url>
         - OVERSEERR_API_KEY=<your-key>
         - TELEGRAM_TOKEN=<your-token>
         - PASSWORD=<your_password>
       restart: unless-stopped
   ```

   The `PASSWORD` variable is optional; set it to `<your_password>` or remove it if not required.

2. **Recreate the Container**:
   Update and restart:

   ```bash
   docker-compose up -d
   ```

   This recreates the container with the updated image.

3. **Verify the Update**:
   Check the logs:

   ```bash
   docker-compose logs overseerr-bot
   ```

   Look for the version log or use `/start` in Telegram.

4. **Clean Up Old Images (Optional)**:
   Remove unused images:

   ```bash
   docker image prune
   ```

**Notes**:
- **Backup Data**: Before updating, back up the data directory:
  - Ubuntu: Back up `/path/to/overseerr-telegram-bot/data` (e.g., `cp -r data data_backup`).
  - Docker/Compose: Back up `/path/to/host/data` (e.g., `cp -r /path/to/host/data /path/to/backup`).
- **Version Tags**: For Docker/Compose, use specific tags (e.g., `:3.0.0`) instead of `:latest` if needed. For Ubuntu, check out specific Git tags or branches.
- **Persistence**: Ubuntu stores data in the `data/` directory within the repository. Docker/Compose uses `-v /path/to/host/data:/app/data` to persist `bot_config.json` and session files.
- **Environment Variables**: Ensure `OVERSEERR_API_URL`, `OVERSEERR_API_KEY`, `TELEGRAM_TOKEN`, and `PASSWORD` (if used) are set consistently. The `PASSWORD` enables password protection, prompting users to enter it with `/start`.
- **Docker Hub Reference**: See [chimpanzeesweetrolls/overseerrrequestviatelegrambot](https://hub.docker.com/repository/docker/chimpanzeesweetrolls/overseerrrequestviatelegrambot) for Docker release notes.
- **Ubuntu Advantage**: Updating via `git pull` allows direct access to source changes, useful for developers or custom setups, but requires manual dependency management compared to Docker’s self-contained images.


---

## 10. Troubleshooting

- **Bot Doesn’t Respond**:
  - Check logs for errors (see [Viewing Logs](#91-viewing-logs)).
  - Verify the Telegram token is correct in `config.py` or Docker variables.
  - Ensure the bot is running (`systemctl status` or `docker ps`).

- **Overseerr Connection Issues**:
  - Test Overseerr accessibility: `curl http://your-ip:5055/api/v1`.
  - Confirm the `OVERSEERR_API_URL` and `OVERSEERR_API_KEY` are correct.
  - Check network settings (e.g., firewall, port 5055 open).

- **Password Issues**:
  - If users can’t log in, verify the `PASSWORD` setting.
  - To reset, update `config.py` or Docker variables and restart the bot.

- **Normal Mode Login Fails**:
  - Ensure users have valid Overseerr accounts.
  - Check `normal_mode_sessions.json` for corrupted data; delete it to reset sessions (back up first).

- **Notifications Not Working**:
  - Verify the Telegram notification agent is enabled in Overseerr (**Settings** > **Notifications**).
  - Test by requesting media and checking Telegram for updates.
  - Check logs for notification-related errors.

- **Admin Commands Not Available**:
  - Confirm your Telegram ID is listed as an admin in `bot_config.json`.
  - Use `/makeadmin <your-Telegram-ID>` from the initial admin account to grant privileges.

- **Docker Data Loss**:
  - Ensure the `./data:/app/data` volume is correctly mapped.
  - Check folder permissions (`chmod -R 755 data`).

For persistent issues, consult the GitHub repository’s issue tracker or community discussions.

---

## 11. Additional Notes

- **Security**:
  - Keep the Telegram Bot Token and Overseerr API key confidential.
  - Use a strong password if enabling `PASSWORD` protection.
