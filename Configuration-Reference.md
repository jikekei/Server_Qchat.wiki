<div align="center">
  <img src="https://raw.githubusercontent.com/jikekei/Server_Qchat/main/assets/readme/doc-reference.svg" width="100%" alt="配置文件参考手册">
</div>

# 配置文件参考手册

本页汇总 **Server_Qcha (Qridge)** 主程序（`appsettings.Local.json`）、LabAPI 服务端插件（`config.yml`）以及轻量查服版（`Server_Qchat_API/appsettings.json`）的全部配置项字典，并提供默认端口与目录速查表。

---

## 一、配置加载优先级

主程序与独立守护进程在启动时按**从低到高**的顺序合并配置（后加载项覆盖同名键）：

1. `appsettings.json` —— 发行包内置基础默认值（升级版本时会被新包替换，**请勿直接在此写入密钥**）；
2. `appsettings.Local.json` —— **推荐使用的本地私有配置文件**（已被 `.gitignore` 忽略，升级时完整保留）；
3. 操作系统环境变量 —— 使用双下划线 `__` 映射层级，例如 `WebPanel__Port=8080`、`MySql__ConnectionString=...`；
4. `data/` 运行态持久化文件 —— 您在 Web 面板上可视化修改的托管服务器列表（`data/localadmin-servers.json`）与机器人运行模式（`data/bot-settings.json`）具有最高运行期优先级。

---

## 二、端口与核心目录速查表

| 默认端口 / 目录 | 归属组件 | 默认绑定 | 用途说明 |
| --- | --- | --- | --- |
| `TCP 8080` | `Server_Qcha.Bot` | `127.0.0.1` | Web 运维面板与 `/api/ops/v1` REST 接口 |
| `TCP 10090` | `Server_Qcha.Daemon` | `127.0.0.1` | Bot 与独立守护进程之间的内部 HTTP 管理端点 |
| `TCP 10087` (+N) | LabAPI 插件 (`Server_Qcha.dll`) | `127.0.0.1` | 下行命令通道与 `QGA1` 权限配置通道（多服按端口区分） |
| `TCP 10088` | `Server_Qcha.Bot` | `127.0.0.1` | 上行通知通道（接收各游戏服注册、心跳与 `.ac` 实时求助） |
| `TCP 6700` | NapCatQQ / OneBot 11 | `127.0.0.1` | NapCat 模式下的正向 WebSocket 通信端口 |
| `TCP 7777` (+N) | `SCPSL` 游戏服务端 | `0.0.0.0` (`UDP/Game`) | 游戏客户端联机端口 |
| `data/` | `Server_Qcha.Bot` | 本地目录 | SQLite 面板库、运维令牌哈希、MySQL 压缩备份与系统更新回滚包 |
| `localadmin-logs/` | `Server_Qcha.Daemon` | 本地目录 | 按 `<实例ID>/<yyyy-MM>/<yyyy-MM-dd>/` 归档的游戏服原始控制台日志 |

---

## 三、主程序与守护进程配置（`appsettings.Local.json`）

### 1. `WebPanel`（Web 运维面板）

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `Enabled` | `bool` | `true` | 是否启动 Web 运维面板与运维 API 服务 |
| `Host` | `string` | `"127.0.0.1"` | 监听网卡地址。默认仅限本机回环；外网直连或局域网访问请设为 `"0.0.0.0"` 并配合防火墙/反代 |
| `Port` | `int` | `8080` | Web 面板 HTTP 监听端口 |
| `SessionMinutes` | `int` | `480` | 登录会话有效期（分钟，默认 8 小时） |
| `DatabasePath` | `string` | `"data/panel.db"` | 面板内置 SQLite 数据库存储路径 |
| `DefaultAdminUsername` | `string` | `"admin"` | 首次初始化创建的超级管理员账号名 |
| `ResetBuiltInPasswordOnStartup` | `bool` | `false` | 忘记密码时的应急开关：临时设为 `true` 重启可重置内置管理员密码并打印至控制台，找回后务必改回 `false` |

### 2. `LocalAdmin`（独立守护进程、SteamCMD 更新与日志归档）

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `Enabled` | `bool` | `true` | 是否启用游戏服进程托管能力 |
| `Mode` | `string` | `"Daemon"` | `"Daemon"` 为独立常驻守护模式（强烈推荐，防掉线）；`"Embedded"` 为内嵌模式 |
| `DaemonUri` | `string` | `"http://127.0.0.1:10090"` | 独立守护进程的内部 HTTP 通信地址 |
| `DaemonToken` | `string` | `""` | Bot 与守护进程通信鉴权密钥，**请自定义 24 位以上随机字符串**（两端需一致） |
| `AutoStartDaemon` | `bool` | `true` | 启动 Bot 时若发现守护进程未运行，自动在后台拉起守护进程 |
| `DefaultExecutablePath` | `string` | 平台路径 | 新增服务器实例时的默认 `SCPSL.exe` / `SCPSL.x86_64` 路径 |
| `LabApiDirectory` | `string` | `""` | 自定义 LabAPI 根目录（含 `plugins/`），用于面板自动检测与批量更新插件；默认自动识别系统标准路径 |
| `ConsoleBufferLines` | `int` | `2000` | Web 实时控制台内存环形缓冲区保留的最大行数 |
| `LogDirectory` | `string` | `"localadmin-logs"` | 游戏服原始控制台文件日志归档根目录 |
| `WriteLogFiles` | `bool` | `true` | 是否将全部采集的 stdout/stderr 实时持久化写入日志文件 |
| `LogExpirationDays` | `int` | `0` | 历史归档日志自动清理保留天数（`0` 表示永久保留） |
| `SteamCmdPath` | `string` | `""` | SteamCMD 可执行文件或目录路径；留空时自动查找，缺失时首次更新自动下载 |
| `SteamAppId` | `int` | `996560` | SCP:SL Dedicated Server 的 Steam AppID |
| `UpdateBetaBranch` | `string` | `""` | 全局默认 Steam 更新分支（留空或 `"public"` 为正式分支） |
| `UpdateValidate` | `bool` | `true` | 执行 SteamCMD 更新时是否附带 `validate` 完整校验文件 |
| `UpdateTimeoutMinutes` | `int` | `60` | 单次 SteamCMD 下载任务最大超时时长（分钟） |
| `UpdateDefaultMode` | `string` | `"auto"` | 默认切换时机：`"auto"`（空闲立即、有人等回合结束）、`"roundEnd"`、`"now"` |
| `UpdatePendingTimeoutMinutes` | `int` | `60` | 暂存完成后等待回合结束的最长分钟数（超时强制切换；设为 `0` 无限等待） |
| `UpdateApplyWhenIdle` | `bool` | `true` | `auto` 模式下等待期间一旦服务器变为空服，立即执行切换 |
| `UpdateHealthCheckSeconds` | `int` | `180` | 切换新版本后的启动健康观察窗口（秒），期间退出或无心跳则自动回滚旧版 |
| `UpdateBackupRetentionDays` | `int` | `7` | 共享回滚备份与差异备份的自动保留天数（`v2.4.4-beta.4+`） |
| `Servers` | `array` | `[]` | 托管服务器实例配置数组（字段见下表） |

#### `LocalAdmin:Servers[*]` 单台服务器实例字段

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `Id` | `string` | `"main"` | 实例唯一标识（仅限英文字母、数字、`_`、`-`） |
| `Name` | `string` | `"主服务器"` | Web 面板展示名称 |
| `ExecutablePath` | `string` | 必填 | 游戏服务端路径（安全限制仅允许文件名 `SCPSL.exe` 或 `SCPSL.x86_64`） |
| `WorkingDirectory` | `string` | `""` | 工作目录，留空自动取可执行文件所在目录 |
| `GamePort` | `int` | `7777` | 游戏监听端口 |
| `ExtraArguments` | `string` | `""` | 附加给游戏进程的启动命令行参数 |
| `InstallDirectory` | `string` | `""` | SteamCMD 安装根目录，留空自动取可执行文件所在目录 |
| `BetaBranch` | `string` | `""` | 单实例覆盖的 Steam 分支名，留空沿用 `UpdateBetaBranch` |
| `AutoStart` | `bool` | `false` | 守护进程启动时是否自动拉起本游戏服 |
| `EnableHeartbeat` | `bool` | `true` | 是否启用主线程心跳监控与静默假死自愈 |
| `HeartbeatSpanMaxThreshold` | `int` | `30` | 心跳失联判定阈值（秒） |
| `HeartbeatRestartInSeconds` | `int` | `11` | 判定假死后执行终止重启的倒计时（秒） |
| `RestartOnCrash` | `bool` | `true` | 进程崩溃退出时是否自动重拉起 |
| `RestartLimit` | `int` | `4` | 滑动窗口期内允许的最大连续自动重启次数 |
| `RestartTimeWindowSeconds` | `int` | `480` | 崩溃重启限流的滑动时间窗口长度（秒） |
| `GracefulStopTimeoutSeconds` | `int` | `30` | 优雅关服等待超时（秒），超时后强制结束进程 |
| `DisableAnsiColors` | `bool` | `true` | 是否剥离原始 ANSI 转义符（Web 面板自身已支持结构化色彩解析） |
| `RedirectStandardStreams` | `bool` | `true` | 是否重定向捕获标准输出与标准错误流 |

### 3. `Bot`、`OfficialQq` 与 `GoCqHttp`（QQ 机器人配置）

| 配置节与字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `Bot:Mode` | `string` | `"NapCat"` | 机器人引擎：`"NapCat"`、`"Official"`、`"Both"` 或 `"None"` |
| `Bot:AllowedGroupIds` | `long[]` | `[]` | NapCat 允许响应普通指令的 QQ 群白名单（空数组为响应所有群） |
| `Bot:AdminUserIds` | `long[]` | `[]` | NapCat 允许执行管理指令的管理员 QQ 号严格白名单（强烈建议配置） |
| `Bot:NotifyGroupIds` | `long[]` | `[]` | 接收日常系统事件通知的 QQ 群列表 |
| `Bot:NotifyPrivateUserIds` | `long[]` | `[]` | 接收日常通知及允许私聊交互的 QQ 号列表 |
| `Bot:AcTargetGroupId` | `long` | `0` | NapCat 接收游戏内 `.ac` 实时求助报警的目标管理群号 |
| `GoCqHttp:WsBaseUri` | `string` | `"ws://127.0.0.1:6700"` | NapCat / OneBot 11 正向 WebSocket 地址 |
| `GoCqHttp:ReconnectDelaySeconds` | `int` | `5` | 断线初始重连间隔（秒），最大退避由 `MaxReconnectDelaySeconds`（默认 `30`）控制 |
| `OfficialQq:ApiBase` | `string` | `"https://api.bot.qq.com"` | 腾讯官方机器人 OpenAPI v2 基地址 |
| `OfficialQq:AppId` | `string` | `""` | 腾讯开放平台机器人 AppID |
| `OfficialQq:ClientSecret` | `string` | `""` | 腾讯开放平台机器人 AppSecret / ClientSecret |
| `OfficialQq:Sandbox` | `bool` | `false` | 是否连接开放平台沙箱环境 |
| `OfficialQq:Intents` | `int` | `33554432` | 官方 WebSocket 事件订阅掩码（群与单聊 `@` 消息事件） |
| `OfficialQq:MaxTextLength` | `int` | `800` | 单条回复最大字符上限，超长自动分段发送 |
| `OfficialQq:AllowActivePush` | `bool` | `false` | 是否启用官方主动消息推送（需开放平台具备主动消息权限） |
| `OfficialQq:AdminOpenIds` | `string[]` | `[]` | 官方模式下允许执行管理指令的管理员 `UserOpenId` 严格白名单 |
| `OfficialQq:AllowedGroupOpenIds` | `string[]` | `[]` | 官方模式下允许响应的群组 `GroupOpenId` 白名单 |
| `OfficialQq:AcTargetGroupOpenId` | `string` | `""` | 官方模式下接收 `.ac` 报警的目标群 `GroupOpenId` |

### 4. `SocketServer`（插件双向 TCP 通信）

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `Host` | `string` | `"127.0.0.1"` | 游戏服插件默认所在主机地址（动态注册的跨机服务器会优先使用其上报的 `connect_host`） |
| `Ports` | `int[]` | `[ 10087 ]` | 各游戏服插件监听的命令端口列表 |
| `NotificationHost` | `string` | `"127.0.0.1"` | 接收插件注册、心跳与 `.ac` 上报的绑定网卡（跨机部署时设为 `"0.0.0.0"` 并加防火墙白名单） |
| `NotificationPort` | `int` | `10088` | 通知监听端口 |
| `AuthToken` | `string` | `""` | **双向 HMAC-SHA256 鉴权密钥**，必须与所有插件 `config.yml` 中的 `auth_token` 完全一致 |
| `ConnectTimeoutMs` | `int` | `10000` | 命令通道连接超时（毫秒） |
| `ReadTimeoutMs` | `int` | `2000` | 命令通道读取响应超时（毫秒） |
| `Retries` / `RetryDelayMs` | `int` | `3` / `1000` | 瞬时失败自动重试次数与间隔（毫秒） |

### 5. `MySql` 与 `MySqlBackup`（数据库与自动备份）

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `MySql:ConnectionString` | `string` | `""` | MySQL 连接串（如 `Server=127.0.0.1;Port=3306;Database=scpsl;User ID=qcha;Password=...;`） |
| `MySqlBackup:Enabled` | `bool` | `true` | 配置了 MySQL 后是否启用每日 `03:00` 自动 `.sql.gz` 备份（关闭后仍可在面板手动触发） |
| `MySqlBackup:DumpExecutable` | `string` | `""` | 自定义 `mysqldump` 可执行文件路径；留空时优先查 `PATH`，缺失时自动下载至 `data/tools/` |

---

## 四、LabAPI 游戏服务端插件配置（`config.yml`）

路径：`LabAPI/configs/<游戏端口>/Server_Qcha/config.yml`（插件总启用开关位于同目录 `properties.yml` 的 `is_enabled`）。

| 键名 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `tcp_port` | `int` | `10087` | 本实例监听的 TCP 命令端口（冲突时自动 `+1` 探测最多 100 个端口） |
| `ip` | `string` | `"127.0.0.1"` | 命令端口绑定 IP（跨机受控时设为宿主机内网/VPN 网卡 IP 或 `"0.0.0.0"`） |
| `server_name` | `string` | `"1服"` | 在 Web 面板与 QQ 群查询回显中展示的服务器名称 |
| `display_mode` | `int` | `2` | 查询附加行模式：`0` 显示查询时间、`1` 显示自定义 `content_text`、`2` 不显示附加行 |
| `content_text` | `string` | `""` | 当 `display_mode: 1` 时附带展示的标语文本 |
| `bot_ip` | `string` | `"127.0.0.1"` | `Server_Qcha.Bot` 所在主机的可达 IP |
| `bot_port` | `int` | `10088` | `Server_Qcha.Bot` 的 `NotificationPort` |
| `auth_token` | `string` | `""` | **HMAC 通信密钥**，必须与 Bot 端 `SocketServer:AuthToken` 逐字一致 |
| `sort_order` | `int` | `0` | 多服列表展示排序权重（`> 0` 按数字升序排列，`0` 为自动排序） |
| `connect_host` | `string` | `""` | 跨机部署时告知 Bot 回连本服命令端口使用的可达 IP（同机部署留空即可） |
| `database_connection_string` | `string` | `""` | 可选：指向与面板同一个 MySQL 数据库的连接串（启用战绩写入与数据库封禁拦截） |
| `database_player_stats_enabled` | `bool` | `true` | 连接数据库时是否累加写入 `PlayerData` 玩家战绩（设为 `false` 可仅保留封禁检查） |
| `debug` | `bool` | `false` | 是否在游戏控制台输出收发帧与心跳调试明细 |
