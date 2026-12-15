<div align="center">
  <img src="https://raw.githubusercontent.com/jikekei/Server_Qchat/main/assets/readme/hero.svg" width="100%" alt="Server_Qcha (Qridge)">
  <p><strong>面向 SCP: Secret Laboratory 的现代化浏览器运维面板、独立守护进程与双引擎 QQ 机器人桥接系统</strong></p>
  <p>
    <strong>简体中文</strong> ·
    <a href="https://jikekei.github.io/Server_Qchat/">🌐 独立在线 Wiki 网站</a> ·
    <a href="https://github.com/jikekei/Server_Qchat/wiki/English-Overview">English Overview</a> ·
    <a href="https://github.com/jikekei/Server_Qchat/wiki/Quick-Start">快速部署</a> ·
    <a href="https://github.com/jikekei/Server_Qchat/releases">下载发行版</a> ·
    <a href="https://github.com/jikekei/Server_Qchat/issues">问题反馈</a>
  </p>
</div>

---

欢迎来到 **Server_Qcha（面板代号 Qridge）** 官方项目 Wiki！

**Server_Qcha (Qridge)** 将 **SCP: Secret Laboratory (SCPSL)** 专用服务器的底层进程托管、实时彩色控制台、SteamCMD 在线不停服更新、游戏内管理员权限热编辑以及 QQ 社群联动统一收拢至响应式浏览器控制台中。依托独立常驻守护进程 `Server_Qcha.Daemon`，管理员在日常升级或重启 Web 面板与机器人时，**底层游戏服持续稳定运行，在线玩家零掉线**。

此外，仓库还提供无需安装任何服务端插件的独立极简查服分支 **[Server_Qchat_API](https://github.com/jikekei/Server_Qchat/wiki/Lightweight-API-Bot)**，满足仅需群内快捷查询人数的轻量场景。

> [!IMPORTANT]
> **版本通道与插件生态提示**
> - **最新正式版（`v2.4.3`）**：支持 MySQL 自动备份、运维 REST API 多令牌管理、SteamCMD 暂存更新与自动回滚、单服内存回收及游戏管理员可视化配置。
> - **最新预发布版（`v2.4.4-beta.3` ~ `v2.4.4-beta.5`）**：自 `v2.4.4-beta.3` 起**全面转向官方 LabAPI 插件生态**（同时支持稳定版游戏服与 **SCP:SL 15.0 Public Beta**），停止维护与分发 EXILED 插件；新增 Steam 分支选择、共享去重备份清理、面板内系统更新检查以及守护管理进程热切换。详见 [版本演进与升级指南](https://github.com/jikekei/Server_Qchat/wiki/Release-History)。

---

## 为什么选择 Qridge 取代官方 LocalAdmin？

| 核心能力 | 官方原生 LocalAdmin | Server_Qcha (Qridge) |
| --- | --- | --- |
| **进程生命周期解耦** | 控制台与游戏服强绑定，关闭或升级必掉线 | **独立守护进程托管**，面板/Bot 重启或升级时玩家零感知 |
| **多端运维体验** | 仅限宿主机本地命令行黑框（需 RDP / SSH） | 桌面 + 移动端自适应 Web 控制台，支持彩色日志过滤与历史归档 |
| **SteamCMD 在线更新** | 需停服手动执行命令行更新 | **后台暂存下载**、回合结束无缝切换、分支切换、启动失败自动回滚 |
| **游戏管理员与权限组** | 手动登录主机修改 `config_remoteadmin.txt` | 面板可视化编辑管理员、徽章与权限节点，插件**在线热生效**，支持跨服复制 |
| **QQ 群服双向联动** | 无原生能力，需额外部署第三方工具 | 内置 **QQ 官方机器人 (OpenAPI v2)** 与 **NapCat (OneBot 11)** 双引擎在线热切换，支持游戏内 `.ac` 一键呼叫群管理 |
| **团队协作与审计** | 接触主机即拥有最高权限，无记录 | 多账号细粒度 RBAC 权限划分、多端同登不顶号、全量操作审计日志 |
| **数据库与自动化** | 无 | MySQL 玩家战绩跨服累计、数据库实时封禁同步、每日自动 `.sql.gz` 备份及 `/api/ops/v1` 运维接口 |

---

## 系统全景架构

```mermaid
graph LR
  subgraph Clients["运维与玩家终端"]
    Browser["桌面 / 手机浏览器"]
    QQ["QQ 群聊 / 私聊"]
    OpsClient["外部脚本 / 监控平台"]
  end

  subgraph BotHost["Server_Qcha.Bot (控制中枢)"]
    Web["Web 运维面板 · RBAC · 审计 · Ops API"]
    Bot["双引擎 QQ 机器人 (Official v2 / NapCat)"]
    Data[("data/ 本地持久化 & 备份")]
  end

  subgraph Supervisor["Server_Qcha.Daemon (独立常驻守护)"]
    Manager["多服进程托管 · 原生管道 · 心跳自愈 · SteamCMD 暂存"]
  end

  subgraph Servers["SCP:SL 专用服务器集群"]
    Game["SCPSL 服务端进程"]
    Plugin["Server_Qcha LabAPI 插件"]
  end

  subgraph Storage["可选共享数据库"]
    MySQL[("MySQL (PlayerData / BanPlayerData)")]
  end

  Browser <-->|"HTTP / HTTPS (8080)"| Web
  OpsClient <-->|"Bearer Token (/api/ops/v1)"| Web
  QQ <-->|"OpenAPI v2 / OneBot 11 WS"| Bot
  Web <--> Data
  Web <-->|"内部鉴权 HTTP (10090)"| Manager
  Manager -->|"原生控制台协议 (-console / -id / -heartbeat)"| Game
  Game --- Plugin
  Plugin <-->|"HMAC-SHA256 双向 TCP (10087 / 10088)"| Bot
  Bot <--> MySQL
  Plugin <--> MySQL
```

---

## 面板界面预览

<div align="center">
  <img src="https://raw.githubusercontent.com/jikekei/Server_Qchat/main/assets/readme/fwqylt-cn.png" width="100%" alt="Qridge 中文网页运维面板">
</div>

---

## Wiki 导航地图（按场景查阅）

| 你的目标 | 推荐阅读页面 | 核心内容摘要 |
| --- | --- | --- |
| **5 分钟首次部署上线** | [快速上手与全平台部署](https://github.com/jikekei/Server_Qchat/wiki/Quick-Start) | Windows / Linux 自包含包部署、初始密码获取、单机回环与跨机集群拓扑 |
| **安装游戏插件与配置 MySQL** | [LabAPI 插件与 MySQL](https://github.com/jikekei/Server_Qchat/wiki/LabAPI-Plugin-and-MySQL) | 稳定版与 15.0 测试服插件安装、`0Harmony.dll` 依赖、玩家战绩、数据库封禁与每日自动备份 |
| **理解防掉线与自愈原理** | [系统架构与独立守护](https://github.com/jikekei/Server_Qchat/wiki/Architecture-and-Daemon) | 守护进程解耦机制、LocalAdmin 原生管道协议、心跳状态机、崩溃限流与内存自动回收 |
| **掌握面板全部运维功能** | [Web 运维面板指南](https://github.com/jikekei/Server_Qchat/wiki/Web-Panel-Guide) | SteamCMD 暂存更新与回滚、系统在线更新、实时控制台、游戏管理员热配置、RBAC 与审计 |
| **配置 QQ 机器人与查指令** | [QQ 机器人与指令大全](https://github.com/jikekei/Server_Qchat/wiki/QQ-Bot-Integration) | 腾讯官方机器人与 NapCat 接入、在线切换、玩家/管理员指令速查表、游戏内 `.ac` 报警 |
| **查阅所有配置字段** | [配置文件参考手册](https://github.com/jikekei/Server_Qchat/wiki/Configuration-Reference) | `appsettings.Local.json`、`config.yml` 全字段字典、默认端口与目录速查表 |
| **对接外部脚本或第三方工具** | [运维 API 与通信协议](https://github.com/jikekei/Server_Qchat/wiki/Operations-API-and-Protocol) | `/api/ops/v1` REST 接口、历史日志分页读取、`v2` HMAC 鉴权报文与 `QGA1` 权限帧协议 |
| **只需无插件极简群内查服** | [轻量无插件查服版](https://github.com/jikekei/Server_Qchat/wiki/Lightweight-API-Bot) | `Server_Qchat_API` 独立组件：零服务端插件、30MB 内存、1 分钟对接 NapCat 查人数 |
| **安全加固、编译源码或迁移** | [安全基线与构建发布](https://github.com/jikekei/Server_Qchat/wiki/Security-and-Maintenance) | 生产安全检查清单、源码编译步骤、CI/CD 发布流程、旧版 EXILED 迁移 LabAPI 对照 |
| **遇到报错或连接失败** | [常见问题与排错 (FAQ)](https://github.com/jikekei/Server_Qchat/wiki/FAQ-and-Troubleshooting) | 面板外网访问、重置密码、`Unauthorized` 鉴权报错、`.ac` 无推送、重启限流排查 |
| **准备跨版本升级** | [版本演进与升级指南](https://github.com/jikekei/Server_Qchat/wiki/Release-History) | 升级前备份规范、维护窗口判定、`v1.0` 至 `v2.4.4-beta.5` 关键演进记录 |
| **Read in English** | [English Overview](https://github.com/jikekei/Server_Qchat/wiki/English-Overview) | Architecture, quick start, configuration overview, and links to English guides |
