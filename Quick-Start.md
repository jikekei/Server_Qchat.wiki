<div align="center">
  <img src="https://raw.githubusercontent.com/jikekei/Server_Qchat/main/assets/readme/doc-guides.svg" width="100%" alt="快速上手与全平台部署">
</div>

# 快速上手与全平台部署指南

本页引导您在 **5 分钟**内完成 **Server_Qcha (Qridge)** 的首次安装、守护托管配置、LabAPI 服务端插件对接与连通性自检。

> [!TIP]
> 如果您**不需要 Web 面板、进程守护与游戏内管理功能**，只想在 QQ 群里零插件查询服务器在线人数，可直接前往 [轻量无插件查服版 (`Server_Qchat_API`)](https://github.com/jikekei/Server_Qchat/wiki/Lightweight-API-Bot)。

---

## 一、运行环境要求

| 组件 | 推荐环境 | 说明 |
| --- | --- | --- |
| **操作系统** | Windows 10 / 11 / Windows Server 2016+ 或 Linux x64 | 官方发布包为**自包含（Self-Contained）ZIP**，内置 `.NET 8` 运行时，开箱即用 |
| **游戏服务端** | SCP: Secret Laboratory Dedicated Server | 通过 SteamCMD（AppID `996560`）安装；支持稳定版与 `15.0 Public Beta` |
| **插件框架** | **LabAPI**（Northwood 官方插件框架） | 自 `v2.4.4-beta.3` 起仅维护 LabAPI 插件；迁移前请先移除同端口旧 EXILED 插件 |
| **QQ 接入（可选）** | 腾讯 QQ 开放平台官方机器人 或 NapCatQQ (OneBot 11) | 仅开启 Web 运维面板时可将 `Bot:Mode` 设为 `"None"` |
| **数据库（可选）** | MySQL 8.0+ | 用于 QQ ↔ Steam 绑定、多服玩家战绩累计、数据库实时封禁及每日自动备份 |

---

## 二、发行包选型说明

前往 [GitHub Releases](https://github.com/jikekei/Server_Qchat/releases) 下载两个压缩包：**主程序包** + **对应游戏版本的 LabAPI 插件包**。

| 压缩包类型 | 文件名示例 | 适用环境与说明 |
| --- | --- | --- |
| **Windows 主程序包** | `Server_Qcha.Bot-vX.Y.Z-win-x64.zip` | 含 `Server_Qcha.Bot.exe`、`Server_Qcha.Daemon.exe`、`runtime/`、`wwwroot/` 及一键 `.bat` 脚本 |
| **Linux 主程序包** | `Server_Qcha.Bot-vX.Y.Z-linux-x64.zip` | 含 Linux x64 自包含可执行程序 `Server_Qcha.Bot`、`Server_Qcha.Daemon` 与 `wwwroot/` |
| **LabAPI 插件（稳定版游戏服）** | `Server_Qcha-LabAPI-v2.4.0.zip` | 适用于基于 LabAPI `1.1.7` 的常规 SCP:SL 专用服务器 |
| **LabAPI 插件（15.0 测试服）** | `Server_Qcha-LabAPI-scpsl-15-public-beta-*.zip` | 适用于 **SCP:SL 15.0 Public Beta**（随服内置 LabAPI `1.2.0`） |

---

## 三、四步完成部署

### 第一步：解压主程序并创建私有配置

将主程序包解压至独立目录（如 Windows `C:\Server_Qcha\` 或 Linux `/opt/server_qcha/`）。**不要直接修改 `appsettings.json`**，推荐复制一份 `appsettings.Local.json` 存放本地路径和密钥（升级时不会被覆盖）：

**Windows PowerShell**
```powershell
Copy-Item appsettings.Example.json appsettings.Local.json
```

**Linux Bash**
```bash
cp appsettings.Example.json appsettings.Local.json
chmod +x Server_Qcha.Bot Server_Qcha.Daemon
```

编辑 `appsettings.Local.json`，重点检查以下核心块（建议生成至少 **24 位随机字符串**分别作为 `DaemonToken` 和 `AuthToken`）：

```json
{
  "WebPanel": {
    "Enabled": true,
    "Host": "127.0.0.1",
    "Port": 8080
  },
  "LocalAdmin": {
    "Enabled": true,
    "Mode": "Daemon",
    "DaemonUri": "http://127.0.0.1:10090",
    "DaemonToken": "请替换为24位以上高强度随机密钥_Daemon",
    "AutoStartDaemon": true,
    "Servers": [
      {
        "Id": "main",
        "Name": "1号主服",
        "ExecutablePath": "C:\\Program Files (x86)\\Steam\\steamapps\\common\\SCP Secret Laboratory Dedicated Server\\SCPSL.exe",
        "GamePort": 7777,
        "AutoStart": false
      }
    ]
  },
  "SocketServer": {
    "Host": "127.0.0.1",
    "Ports": [ 10087 ],
    "NotificationHost": "127.0.0.1",
    "NotificationPort": 10088,
    "AuthToken": "请替换为24位以上高强度随机密钥_Plugin"
  }
}
```

> [!NOTE]
> - Linux 下的 `ExecutablePath` 通常指向服务端安装目录内的 `/path/to/scpsl/SCPSL.x86_64`（系统出于安全校验仅允许文件名 `SCPSL.exe` 或 `SCPSL.x86_64`）。
> - 若有多台游戏服，在 `LocalAdmin:Servers` 中依次添加实例，并在 `SocketServer:Ports` 中填入各服对应的命令端口（如 `[ 10087, 10089, 10091 ]`）。

---

### 第二步：启动服务并登录 Web 面板

- **Windows 推荐启动方式**：
  - 双击 **`一键启动(守护+机器人).bat`**（分别打开守护进程与机器人控制台窗口）；或
  - 直接运行 **`Server_Qcha.Bot.exe`**（当 `"AutoStartDaemon": true` 时，Bot 会自动检测并在后台静默拉起 `Server_Qcha.Daemon.exe`）。
- **Linux 启动方式**：
  - 执行 `./Server_Qcha.Bot`（或通过 `systemd` / `screen` / `tmux` 托管）。

首次启动时，控制台会打印一次性随机生成的超级管理员初始密码：

```text
===== Web 面板 Qridge =====
  登录地址 : http://127.0.0.1:8080/
  用户名   : admin
  密　码   : aB3#dE9$kL
  （密码每次首次创建时随机生成；首次登录后请在「账号管理」中立即修改）
=========================================
```

打开浏览器访问 `http://127.0.0.1:8080/` 登录，进入 **「服务器进程」** 页面即可看到守护进程在线状态指标与配置好的游戏服实例。

---

### 第三步：部署 LabAPI 游戏服务端插件

1. 解压与游戏版本对应的 LabAPI 插件包：
   - 将 `Server_Qcha.dll` 放入游戏配置目录下的 `LabAPI/plugins/<游戏端口>/`（例如 `7777`）：
     - **Windows**：`%APPDATA%\SCP Secret Laboratory\LabAPI\plugins\7777\Server_Qcha.dll`
     - **Linux**：`~/.config/SCP Secret Laboratory/LabAPI/plugins/7777/Server_Qcha.dll`
   - 将压缩包内 `dependencies/` 文件夹中的所有依赖 DLL（含热应用权限配置必需的 `0Harmony.dll`）放入对应依赖目录：
     - **SCP:SL 15.0 Public Beta**：`LabAPI/dependencies/<游戏端口>/`
     - **稳定版 SCP:SL (LabAPI 1.1.7)**：`LabAPI/plugins/<游戏端口>/dependencies/`
2. 在 Web 面板中点击 **「启动」** 拉起一次游戏服，LabAPI 会自动生成插件配置文件：`LabAPI/configs/<游戏端口>/Server_Qcha/config.yml`。
3. 编辑该 `config.yml`，确保 `auth_token` 与主程序 `SocketServer:AuthToken` **完全一致**：

```yaml
tcp_port: 10087
ip: 127.0.0.1
server_name: 1号主服
bot_ip: 127.0.0.1
bot_port: 10088
auth_token: 请替换为24位以上高强度随机密钥_Plugin
debug: false
```

4. 在控制台执行 `reload configs` 或通过面板重启一次游戏服使配置生效。

---

### 第四步：连通性自检清单

部署完成后，按以下 4 项确认全链路打通：

1. **守护链路正常**：「服务器进程」顶部卡片显示守护进程 **运行中**，能看到 PID、工作集内存与运行时长。
2. **原生控制台链路正常**：启动游戏服后，实时控制台能滚动显示彩色启动日志，心跳状态变为正常。
3. **插件双向通信正常**：「服务器总览」中该服务器状态在线，能在「多服交互」中查看在线玩家列表（无 `Unauthorized` 报错）。
4. **群服联动正常（如已启用 QQ 机器人）**：在 QQ 群发送 `cx`（官方机器人需 `@机器人 cx`）有返回；游戏内按 `~` 输入 `.ac 测试报警` 能在目标管理群收到告警卡片。

---

## 四、典型部署拓扑与防火墙矩阵

### 场景 A：单机同机部署（强烈推荐）

`Server_Qcha.Bot`、`Server_Qcha.Daemon` 与 `SCPSL` 游戏服部署在同一台机器上：

- **内部通信全走回环 (`127.0.0.1`)**：`DaemonUri` (`10090`)、`SocketServer:Host` (`10087`)、`NotificationHost` (`10088`) 及插件 `ip` / `bot_ip` 全部保持 `127.0.0.1`，公网零暴露。
- **外部访问面板**：
  - 最安全做法是通过 **Nginx / Caddy 反向代理 HTTPS** 到本机 `127.0.0.1:8080`；
  - 若需直接对外开放 `8080`，将 `WebPanel:Host` 改为 `"0.0.0.0"`，并在云安全组与系统防火墙中放行 `TCP 8080`。

### 场景 B：跨机分布式集群部署

当一台中心管理机运行 `Server_Qcha.Bot`，多台远程宿主机分别运行各自的 `Server_Qcha.Daemon` 和游戏服时：

```mermaid
graph TB
  subgraph Master["中心管理机 (运行 Server_Qcha.Bot)"]
    Panel["WebPanel (:8080)"]
    Notify["NotificationListener (:10088)"]
  end

  subgraph Node1["游戏宿主机 A (VPN / 内网互通)"]
    D1["Server_Qcha.Daemon (:10090)"]
    G1["SCPSL 1服 + LabAPI (:10087)"]
  end

  subgraph Node2["游戏宿主机 B (VPN / 内网互通)"]
    D2["Server_Qcha.Daemon (:10090)"]
    G2["SCPSL 2服 + LabAPI (:10087)"]
  end

  Panel -->|"HTTP + DaemonToken"| D1
  Panel -->|"HTTP + DaemonToken"| D2
  Panel -->|"TCP 命令 + HMAC AuthToken"| G1
  Panel -->|"TCP 命令 + HMAC AuthToken"| G2
  G1 -->|"TCP 注册/心跳/.ac + HMAC"| Notify
  G2 -->|"TCP 注册/心跳/.ac + HMAC"| Notify
```

> [!WARNING]
> 插件与 Bot 之间的 TCP 协议带 **HMAC-SHA256 签名与防重放校验**，但**载荷本身未经过 TLS 加密**。跨主机部署请务必组建 **WireGuard / Tailscale 等虚拟专网 (VPN) 或云内网 VPC**，并在防火墙层面严格将 `10087`、`10088`、`10090` 端口限制为对端机器内网 IP！

---

## 五、附带运维脚本速查（Windows 包）

| 脚本文件名 | 作用 | 推荐场景 |
| --- | --- | --- |
| `一键启动(守护+机器人).bat` | 依次启动独立守护进程与 Bot 主程序 | 服务器开机、完整启动运维面板与机器人 |
| `启动守护进程(Daemon).bat` | 仅在后台启动 `Server_Qcha.Daemon.exe` | 仅需维持游戏服托管自愈，暂不运行 Bot 时 |
| `停止守护进程.bat` | 安全终止守护进程及其托管的所有游戏服 | 停服维护、升级守护进程 Host 本体或宿主机关机前 |

---

**下一步推荐阅读**：
- [Web 运维面板指南](https://github.com/jikekei/Server_Qchat/wiki/Web-Panel-Guide) —— 配置内存回收、SteamCMD 在线更新与游戏内管理员权限组
- [QQ 机器人与指令大全](https://github.com/jikekei/Server_Qchat/wiki/QQ-Bot-Integration) —— 对接腾讯官方 QQ 机器人或 NapCatQQ
- [LabAPI 插件与 MySQL](https://github.com/jikekei/Server_Qchat/wiki/LabAPI-Plugin-and-MySQL) —— 开启玩家战绩统计、跨服数据库封禁与每日自动备份
