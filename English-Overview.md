<div align="center">
  <img src="https://raw.githubusercontent.com/jikekei/Server_Qchat/main/assets/readme/hero-en.svg" width="100%" alt="Server_Qcha (Qridge)">
  <p><strong>A browser-based operations panel, standalone daemon, and QQ bot bridge for SCP: Secret Laboratory</strong></p>
  <p>
    <a href="https://github.com/jikekei/Server_Qchat/wiki">简体中文首页</a> ·
    <strong>English Overview</strong> ·
    <a href="https://github.com/jikekei/Server_Qchat/releases">Releases</a> ·
    <a href="https://github.com/jikekei/Server_Qchat/tree/main/docs/en">English Docs in Repo</a>
  </p>
</div>

---

## Overview

**Server_Qcha (Qridge)** brings the **SCP: Secret Laboratory (SCP:SL)** dedicated server console, process supervision, zero-downtime SteamCMD updates, live in-game administrator management, and QQ community integration into a single responsive web panel.

Because game servers run under the standalone **`Server_Qcha.Daemon`** supervisor rather than inside the web/bot process, operators can restart or upgrade `Server_Qcha.Bot` while active game rounds continue uninterrupted.

For communities that only need a zero-plugin player-count bot in QQ groups, the repository also provides **[Server_Qchat_API](https://github.com/jikekei/Server_Qchat/blob/main/docs/en/guides/api-bot.md)**, a lightweight standalone OneBot 11 client querying public server-list APIs.

> [!IMPORTANT]
> **Release Channels & LabAPI Transition**
> - **Latest Stable (`v2.4.3`)**: Includes MySQL automated daily `.sql.gz` backups, multi-token Operations REST API (`/api/ops/v1`), staged SteamCMD updates with automatic rollback, per-server memory reclamation, and live Game Admin editing.
> - **Pre-release Channel (`v2.4.4-beta.3` – `v2.4.4-beta.5`)**: Starting with `v2.4.4-beta.3`, **the project exclusively supports LabAPI** (covering both current SCP:SL dedicated servers and **SCP:SL 15.0 Public Beta**) and discontinues EXILED plugin distribution. Recent betas also add Steam branch selection, deduplicated 7-day rollback backups, in-panel System Update checks, and hot-swappable daemon management processes.

---

## Why Qridge?

| Capability | Official LocalAdmin | Server_Qcha (Qridge) |
| --- | --- | --- |
| **Panel or bot restarts** | Console lifecycle is tied to LocalAdmin | Standalone daemon keeps game servers online across panel/bot restarts |
| **Desktop & mobile access** | Local host terminal (requires RDP / SSH) | Responsive web console with mobile drawer layout and ANSI log filtering |
| **SteamCMD updates & rollback** | Manual stop and command-line update | Background staging (`.qcha-staging`), round-end switch, branch selection, and auto-rollback on startup failure |
| **In-game admins & groups** | Manual edits to `config_remoteadmin.txt` | Visual editor in panel, cross-server group copy, and live hot-reload via `QGA1` protocol |
| **Team access & audit** | Full host access for all operators | Multi-account RBAC (`servers.view`, `servers.control`, `accounts.manage`, `game-admin.manage`) and full audit logs |
| **QQ integration** | External tooling required | Dual engine: Tencent Official QQ Bot (OpenAPI v2) & NapCat (OneBot 11) with live switching and `.ac` alerts |

---

## Architecture

```mermaid
graph LR
  subgraph Clients["Clients"]
    Browser["Desktop or mobile browser"]
    QQ["QQ group or direct message"]
    Automation["Scripts / Monitoring"]
  end
  subgraph BotHost["Server_Qcha.Bot"]
    Web["Web panel · RBAC · Audit · Ops API"]
    Bot["Official QQ v2 or NapCat"]
    Data[("data/ persistent storage")]
  end
  subgraph Supervisor["Server_Qcha.Daemon"]
    Manager["Server supervision · heartbeat · recovery · SteamCMD"]
  end
  subgraph Servers["SCP:SL dedicated servers"]
    Game["Game server process"]
    Plugin["LabAPI plugin"]
  end
  Browser <-->|"HTTP 8080"| Web
  Automation <-->|"Bearer Token"| Web
  Web <--> Data
  QQ <--> Bot
  Web <-->|"Internal HTTP (10090)"| Manager
  Manager --> Game
  Game --- Plugin
  Plugin <-->|"HMAC-authenticated TCP (10087 / 10088)"| Bot
```

<div align="center">
  <img src="https://raw.githubusercontent.com/jikekei/Server_Qchat/main/assets/readme/fwqylt-en.png" width="100%" alt="Qridge web operations panel in English">
</div>

---

## Quick Start

### 1. Download and Configure

Download the self-contained `win-x64` or `linux-x64` archive from [GitHub Releases](https://github.com/jikekei/Server_Qchat/releases) and extract it. Copy the sample configuration into `appsettings.Local.json` (git-ignored):

```powershell
# Windows PowerShell
Copy-Item appsettings.Example.json appsettings.Local.json
```

```bash
# Linux
cp appsettings.Example.json appsettings.Local.json
```

Configure in `appsettings.Local.json`:
- **`WebPanel`**: Bind `Host` (`127.0.0.1` by default; set to `0.0.0.0` behind a firewall/reverse proxy for remote access) and `Port` (`8080`).
- **`LocalAdmin`**: Keep `"Mode": "Daemon"`, set a strong random **`DaemonToken`** (24+ characters), and add your `SCPSL.exe` / `SCPSL.x86_64` instances under `Servers`.
- **`SocketServer`**: Set a strong random **`AuthToken`** (24+ characters) and list each server plugin's command port in `Ports` (default `[ 10087 ]`).

### 2. Install the LabAPI Game Plugin

1. Download the LabAPI plugin package matching your SCP:SL version from [Releases](https://github.com/jikekei/Server_Qchat/releases).
2. Place `Server_Qcha.dll` into `LabAPI/plugins/<game_port>/` and place bundled `dependencies/` (including `0Harmony.dll`) into the corresponding LabAPI dependencies folder (`LabAPI/dependencies/<port>/` on SCP:SL 15.0 Public Beta, or `LabAPI/plugins/<port>/dependencies/` on LabAPI 1.1.7).
3. Start the server once to generate `LabAPI/configs/<game_port>/Server_Qcha/config.yml`, then match `tcp_port`, `bot_ip`, `bot_port` (`10088`), and `auth_token` with `appsettings.Local.json`.

### 3. Launch Services and Sign In

- **Windows**: Run `一键启动(守护+机器人).bat` or launch `Server_Qcha.Bot.exe` directly (with `AutoStartDaemon: true`, it automatically spawns the daemon).
- **Linux**: Run `./Server_Qcha.Bot`.
- Open `http://127.0.0.1:8080/` and sign in with `admin` and the one-time initial password printed in the startup console, then change your password under **Account Management**.

> [!WARNING]
> Plugin-to-Bot TCP traffic uses HMAC-SHA256 authentication (`v2|` envelope) with anti-replay timestamps and nonces, **not TLS encryption**. For multi-host deployments, route traffic over a private network or VPN and restrict source IPs with host firewalls.

---

## Default Ports Reference

| Port | Direction | Component | Purpose |
| --- | --- | --- | --- |
| `8080` | Browser → Bot | `WebPanel:Port` | Web operations panel & `/api/ops/v1` REST API |
| `10090` | Bot → Daemon | `LocalAdmin:DaemonUri` | Internal HTTP management channel between Bot and Daemon |
| `10087` | Bot → Plugin | `SocketServer:Ports` / `tcp_port` | Per-server TCP command channel & `QGA1` Game Admin frames |
| `10088` | Plugin → Bot | `SocketServer:NotificationPort` / `bot_port` | Server registration, heartbeats, and `.ac` player alert push |
| `6700` | Bot → NapCat | `GoCqHttp:WsBaseUri` | OneBot 11 forward WebSocket endpoint (when using NapCat mode) |

---

## Detailed English Guides in Repository

For full English documentation tracked alongside code in the repository, see:
- [Getting Started & Deployment](https://github.com/jikekei/Server_Qchat/blob/main/docs/en/guides/getting-started.md)
- [Web Panel & Standalone Daemon](https://github.com/jikekei/Server_Qchat/blob/main/docs/en/guides/web-panel.md)
- [QQ Bot & Game-Server Integration](https://github.com/jikekei/Server_Qchat/blob/main/docs/en/guides/bot-guide.md)
- [LabAPI Plugin Guide](https://github.com/jikekei/Server_Qchat/blob/main/docs/en/guides/plugin-guide.md)
- [Configuration Reference](https://github.com/jikekei/Server_Qchat/blob/main/docs/en/guides/configuration.md)
- [Database Security & Live Tests](https://github.com/jikekei/Server_Qchat/blob/main/docs/en/guides/database-security.md)
- [Lightweight API Query Bot](https://github.com/jikekei/Server_Qchat/blob/main/docs/en/guides/api-bot.md)
- [FAQ & Troubleshooting](https://github.com/jikekei/Server_Qchat/blob/main/docs/en/guides/faq.md)
