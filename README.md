# Kern MCP

[نسخه فارسی (Persian README)](README.fa.md)

**Kern MCP** connects your local machine to **Gemini**, **ChatGPT (Custom MCP)**, **Claude Desktop**, and **Cursor** with granular local permission controls, a native Windows desktop app, and built-in Skill Hubs.

## Highlights
- **Native Windows Desktop App (`Kern.exe`):** Clean dark interface with instant **FA / EN** language switching and system tray support.
- **Cross-Platform Support:** Dedicated builds for **Windows (x64 & x86)**, **Linux**, and **macOS** (separate App and Web UI launchers on Unix).
- **Gemini & ChatGPT Ready:** Works out of the box with OAuth, read-only & full action tools, and a ready-to-upload `assets/kern_256.png` icon for ChatGPT Custom MCP plugins.
- **Skill Hubs & Local Sync:** Install skills from GitHub, `skills-hub.ai`, and `iflytek/skillhub`, and sync them to Cursor, Claude Code, Windsurf, and OpenClaw.
- **Local Security Controls:** Master kill-switch, per-action toggles, workspace sandboxing, and connected AI account quota monitoring.

## Download
Grab the latest installer for your OS from the **[Releases](https://github.com/Noperi-00/kern-mcp/releases/latest)** page:

| Platform | Installer |
| --- | --- |
| Windows 64-bit | `Kern_Setup_win_x64.exe` |
| Windows 32-bit | `Kern_Setup_win_x86.exe` |
| Linux | `Kern_Linux_Universal.tar.gz` |
| macOS | `Kern_macOS_Universal.tar.gz` |

## Licensing
Kern MCP is licensed software (single-user per machine).  
To purchase or manage your license key, open the official Telegram bot: **[@KernMcpBot](https://t.me/KernMcpBot)**.

Enter your license key during the final step of installation (an active internet connection is required for initial registration and periodic verification).

## Connecting to ChatGPT & Gemini
1. Start **Kern** and click **Start Server & Tunnel**.
2. Copy the **MCP URL** shown in the dashboard.
3. **Gemini:** Add a Custom Connector with the MCP URL and sign in using your Admin Password.
4. **ChatGPT:** Go to `Plugins -> Add custom MCP server`, paste the MCP URL, select **OAuth**, and optionally upload `assets/kern_256.png` as the plugin icon.

---
Built by **Noperi-00** · Support: [@Noperi_00](https://t.me/Noperi_00)
