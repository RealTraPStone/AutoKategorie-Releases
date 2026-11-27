# 🎮 Auto Kategorie for Twitch & Streamer.bot

[Deutsch](README.md) · **English**

![Auto Kategorie for Twitch and Streamer.bot](assets/autokategorie-banner.svg)

Auto Kategorie runs in the background on Windows and detects the game in the foreground. When you go live on Twitch, it uses **Streamer.bot** to set the matching category.

**🔌 Requirement:** Streamer.bot with your Twitch broadcaster account connected. [Download Streamer.bot](https://streamer.bot/downloads)

**[⬇️ Download the latest version](https://github.com/RealTraPStone/AutoKategorie-Releases/releases/latest)**  
Download the ZIP under **Assets**. It includes the Windows app, German and English setup guides, the Streamer.bot import code, and C# files for manual setup.

## ✨ Features

- 🎯 **Automatic category switching** when a game is detected and Twitch confirms that you are live. Demo suffixes are removed from category names.
- 🕹️ **Game detection** for Steam, EA, Epic Games and Ubisoft. Add detected games in bulk, map an executable manually, or scan for new installations in the background.
- 🎲 **Optional stream titles** from a shared list or templates for each game. Use `{Game}` or `{Spiel}` to insert the game name. Titles longer than 140 characters are skipped.
- 🧪 **Diagnostics** check game detection, connection and live status without changing anything on Twitch.
- 🎨 **Customizable dashboard** with light and dark modes and a custom accent color.
- 🔄 **Automatic updates** check for stable GitHub releases shortly after startup and once per hour.
- 🚀 **Start with Windows** can be enabled from the notification area menu.

## ⚙️ Setup

1. Extract the ZIP and open **READ-ME-FIRST-EN.txt**.
2. Connect Twitch in Streamer.bot and start its WebSocket server.
3. Launch **Auto-Kategorie.exe**. To switch the interface to English, choose **Sprache / Language → English** from the notification area menu, then restart the app.
4. In the dashboard under **Connection**, copy the Streamer.bot import code. You can also use **Streamerbot-Import.txt**. Paste it into **Import** in Streamer.bot and review the preview. The import adds one combined action with category and title support and three Twitch live-status triggers. The guide also covers manual setup.
5. Enter your WebSocket details under **Connection**, then add your games under **Manage games**.

| Setup | Connection |
| --- | --- |
| 🖥️ **One PC** | Run both apps on the same PC. With the default port, use `ws://127.0.0.1:8080/`. |
| 🖥️🖥️ **Two PCs** | Run Auto Kategorie on the gaming PC and Streamer.bot on the streaming PC. Use the streaming PC’s LAN address and WebSocket port. |

Keep `AutoKategorie-Update.ps1` and `AutoKategorie.release-id` next to the EXE for automatic updates. For manual updates, keep your existing `einstellungen.json`. Older installations can still receive updates under their existing EXE name.
