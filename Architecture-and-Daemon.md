<div align="center">
  <img src="https://raw.githubusercontent.com/jikekei/Server_Qchat/main/assets/readme/doc-reference.svg" width="100%" alt="系统架构与独立守护进程">
</div>

# 系统架构与独立守护进程详解

自 `v2.0` 架构重构以来，**Server_Qcha (Qridge)** 的核心设计目标是**彻底取代官方命令行黑框 `LocalAdmin.exe`**，消除“控制台重启导致全服玩家掉线”的单点故障，并为多实例集群提供金融级的心跳监控、静默卡死自愈与自动内存回收。

---

## 一、核心组件解耦模型

系统由三个各司其职的运行时层组成：

| 组件层 | 可执行程序 / 产物 | 核心职责 | 故障/重启影响半径 |
| --- | --- | --- | --- |
| **控制与交互中枢** | `Server_Qcha.Bot` | 提供 Web 运维面板（Vue 3 前端 + 后端服务）、RBAC 鉴权、审计日志、`/api/ops/v1` 运维接口、双引擎 QQ 机器人及 MySQL 定时备份 | 重启或升级时**仅短暂断开网页和 QQ 响应**，游戏服与在线对局**零影响** |
| **独立常驻守护层** | `Server_Qcha.Daemon` | 担任 `SCPSL` 游戏进程的直接父进程，维护原生控制台 TCP 管道、心跳状态机、崩溃重启限流、内存超限回收与 SteamCMD 暂存切换 | 常驻低开销运行；`v2.4.4-beta.5+` 起进一步拆分常驻 **Host** 与可热切换的**管理进程** |
| **游戏内桥接插件** | `Server_Qcha.dll` (LabAPI) | 驻留于各 `SCPSL` 实例内，监听下行控制指令、热应用 `config_remoteadmin.txt`（`QGA1`）、上报心跳与 `.ac` 求助、读写 MySQL 战绩与封禁 | 随单台游戏服生命周期运行，单实例故障互不波及 |

```mermaid
graph LR
  Browser["浏览器 / 手机控制台"]
  Bot["Server_Qcha.Bot (Web 面板 & QQ Bot)"]
  Daemon["Server_Qcha.Daemon (常驻独立守护)"]
  Game["SCPSL.exe / SCPSL.x86_64"]

  Browser <-->|"HTTP 8080"| Bot
  Bot <-->|"内部 HTTP 10090 + DaemonToken"| Daemon
  Daemon -->|"原生控制台 TCP 管道 & -id PID"| Game
  Bot -.->|"随时重启 / 升级面板或机器人"| Safe["守护与游戏服持续运行，在线玩家零掉线"]
```

> [!TIP]
> **v2.4.4-beta.5+ 守护进程管理层热切换**
> 在 `v2.4.4-beta.5` 及更高版本中，独立守护架构进一步将持有游戏子进程与控制台句柄的**常驻 Host** 与对外提供管理 API 的**管理进程**分离。执行「热重启管理进程」时，系统会先拉起候选管理进程并校验版本及 Host 连接，验证通过后平滑切换，旧进程保留 15 秒排空请求，从而在不停止游戏服的前提下更新管理逻辑（仅替换底层 Host 本体时才需停服维护窗口）。

---

## 二、官方 LocalAdmin 原生管道协议接管

为什么使用 Qridge 后**完全不需要再运行官方 `LocalAdmin.exe`**？

因为 `Server_Qcha.Daemon` 从底层 100% 实现了官方 LocalAdmin 与 `SCPSL` 游戏引擎之间的原生控制台通信协议：

1. **动态分配专属本地端口**：每启动一个游戏实例，守护进程都在本地回环上绑定一个独立随机 TCP 监听端口作为控制台服务端。
2. **标准启动参数注入**：守护进程以如下官方标准参数拉起 `SCPSL.exe` / `SCPSL.x86_64`：
   - `-console <port>`：指定游戏引擎回连的本地控制台 TCP 端口；
   - `-id <daemon_pid>`：绑定父守护进程 PID，确保进程归属关系受控；
   - `-heartbeat <threshold>`：启用主线程原生心跳帧上报；
   - `-port <game_port>` 及用户配置的 `ExtraArguments`。
3. **双向二进制帧编解码**：
   - **上行流**：实时解析游戏引擎发回的带长度前缀数据帧、控制码与 ANSI 颜色序列，一边写入内存环形缓冲区（默认 `2000` 行，供 Web 控制台毫秒级拉取），一边按日持久化落盘至 `localadmin-logs/`；
   - **下行流**：将管理员在 Web 控制台输入的原生命令（如 `sr`、`rnr`、`ban`、`reload configs`）封装为标准下行帧安全写入游戏主进程。

---

## 三、心跳有限状态机（FSM）与静默卡死自愈

在 Unity / Mono 服务端环境中，死锁、主线程卡死或底层网络栈挂起往往表现为**进程并未退出（PID 仍在），但服务器已停止响应任何玩家数据包**。仅靠监听进程 `Exited` 事件无法发现此类“假活”故障。

`Server_Qcha.Daemon` 为每台托管游戏服维护一个独立的心跳有限状态机：

```mermaid
stateDiagram-v2
  [*] --> Stopped: 初始未启动
  Stopped --> AwaitingFirstHeartbeat: 启动 SCPSL 进程 (80s 启动宽限期)
  AwaitingFirstHeartbeat --> Active: 收到首个主线程心跳帧 (0x17)
  AwaitingFirstHeartbeat --> CrashRecovery: 宽限期超时或启动即退出
  Active --> Active: 周期收到心跳帧 (间隔 < 30s)
  Active --> HangDetected: 心跳间隔超出阈值 (默认 30s)
  HangDetected --> CrashRecovery: 倒计时 (默认 11s) 后终止挂起进程
  CrashRecovery --> AwaitingFirstHeartbeat: 滑动窗口配额充足，自动重拉起
  CrashRecovery --> CircuitOpen: 480s 内连续崩溃达 4 次，熔断暂停自愈
  CircuitOpen --> AwaitingFirstHeartbeat: 管理员修复故障后手动启动
```

- **启动宽限期（`AwaitingFirstHeartbeat`）**：默认给予 **80 秒**首包宽限期，避免服务器冷启动加载大型地图和大量插件时被误判卡死。
- **活跃期检测（`Active`）**：持续追踪游戏主线程发送的 `0x17` 心跳控制帧；当超过 `HeartbeatSpanMaxThreshold`（默认 **30 秒**）未收到心跳时判定陷入静默假死，经过 `HeartbeatRestartInSeconds`（默认 **11 秒**）缓冲后强制回收僵尸进程并重新拉起。

---

## 四、滑动时间窗口防崩溃死循环（熔断保护）

当服务器由于配置文件语法损坏、端口冲突或核心插件致命异常导致“启动即崩”时，如果守护进程无限制循环重启，将迅速打满宿主机 CPU 与磁盘日志 I/O。

守护引擎采用**滑动时间窗口限流策略**：
- 默认配置：`RestartTimeWindowSeconds = 480`（8 分钟窗口），`RestartLimit = 4`（最多连续自动重启 4 次）。
- 当窗口期内连续崩溃次数耗尽配额时，守护进程自动触发**熔断保护**，停止自动重启并在 Web 面板标记异常状态。
- 管理员排查 `localadmin-logs/` 修复根因后，在 Web 面板点击「启动」即可重置计数并恢复托管。

---

## 五、单服智能内存自动回收

长时间高负载运行的 SCP:SL 实例（尤其搭载复杂玩法插件时）常会出现 Mono 堆内存与非托管内存持续缓慢增长的问题。Qridge 内置了**对玩家体验最友好的无感内存回收策略**：

1. **默认阈值**：每台服务器默认内存回收上限为 **`2048 MiB`（2 GiB）**，可在面板「服务器进程 → 编辑配置」中按服调整，设为 `0` 即关闭该服自动回收。
2. **防抖采样机制**：
   - 游戏进程启动运行满 **10 分钟**后才开始检测；
   - 每 **15 秒**采样一次物理工作集（Working Set），**连续 3 次采样均超过阈值**才正式触发回收计划，彻底避免回合加载瞬时尖峰误触发。
3. **分场景优雅重启**：
   - **有真实玩家在线时**：守护进程向游戏控制台下发原生 **`rnr`（RestartNextRound）** 指令预约本回合结束后重启。当前对局完全不受打扰；回合结算结束后，游戏服务端自动通知全体客户端重连原地址，同时进程重启释放全部内存！
   - **空服无人在线时**：直接执行优雅重启，快速释放资源（若游戏未确认 `rnr`，也会自动回退为等待空服再重启）。
   - **互斥保护**：当服务器正处于 SteamCMD 在线更新流程时，自动暂停内存回收调度，避免生命周期冲突。

---

## 六、运行时数据集中隔离（`data/`）

为了方便跨机器迁移、容器化挂载与日常备份，所有由系统在运行期产生或持久化的状态文件均集中存放在工作目录下的 `data/` 目录中：

| 路径 | 用途说明 |
| --- | --- |
| `data/panel.db` (`-wal` / `-shm`) | Web 面板内置 SQLite 数据库（账号、RBAC 角色权限、会话哈希、审计日志、24h 在线采样数据） |
| `data/bot-settings.json` | Web 面板在线热切换保存的机器人引擎运行态覆盖配置 |
| `data/localadmin-servers.json` | Web 面板中可视化新增或修改的托管游戏服实例定义 |
| `data/localadmin-update-schedules.json` | SteamCMD 定时自动检查与一次性预约更新计划（位于托管端） |
| `data/operations-api.json` | `/api/ops/v1` 运维 API 开关与多令牌元数据（仅存储令牌哈希，不存明文） |
| `data/mysql-backups/` | MySQL 每日自动备份与手动导出的 `.sql.gz` 压缩归档文件 |
| `data/tools/` | 自动按需下载缓存的官方 `mysqldump` 客户端工具 |
| `data/system-updates/` | `v2.4.4-beta.5+` 系统更新与 LabAPI 插件升级前的自动回滚备份（`plugin-backup/<端口>`） |
| `localadmin-logs/` | 按 `<实例ID>/<yyyy-MM>/<yyyy-MM-dd>/` 归档的游戏服全量控制台原始输出文件 |
