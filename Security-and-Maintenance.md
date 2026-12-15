<div align="center">
  <img src="https://raw.githubusercontent.com/jikekei/Server_Qchat/main/assets/readme/doc-reference.svg" width="100%" alt="安全基线、源码构建与迁移维护">
</div>

# 安全基线、源码构建、CI/CD 与迁移指南

本页汇总生产环境部署 **Server_Qcha (Qridge)** 的安全加固规范、从源码编译与自动化测试流程、GitHub Actions 发布流水线机制，以及旧版 EXILED 插件向官方 LabAPI 迁移的注意事项。

---

## 一、生产环境安全加固检查清单

在将服务器正式对外开放前，请逐项核对以下 6 条安全基线：

1. **替换高强度随机通信密钥（严禁留空或使用默认示例值）**
   - 为 `LocalAdmin:DaemonToken` 与 `SocketServer:AuthToken`（连同各服插件 `config.yml` 中的 `auth_token`）分别生成**至少 24 位的高熵随机字符串**；
   - 当检测到密钥留空或仍为历史默认值 `QchaSecret_123` 时，程序与插件会在启动日志中持续输出安全告警。
2. **默认最小化回环监听（`127.0.0.1`）**
   - 单机部署时，保持 `DaemonUri` (`10090`)、`SocketServer:Host` (`10087`)、`NotificationHost` (`10088`) 及 MySQL 的 `bind-address` 全部绑定在 **`127.0.0.1`**；
   - Web 面板如需对公网提供访问，优先通过 **Nginx / Caddy 配置 HTTPS 反向代理**至本机 `127.0.0.1:8080`，并及时修改首次启动生成的 `admin` 初始密码。
3. **跨机通信必须走私网或 VPN**
   - 插件与 Bot 之间的 `v2|` / `QGA1` TCP 报文提供严格的 HMAC-SHA256 身份认证与防重放保护，但**报文正文未做 TLS 加密**；跨主机集群请通过云 VPC 内网或 WireGuard / Tailscale 组网通信，并用防火墙白名单限制入站源 IP。
4. **显式锁定 QQ 管理指令白名单**
   - 在 `appsettings.Local.json` 中显式配置 `Bot:AdminUserIds`（NapCat 模式）或 `OfficialQq:AdminOpenIds`（官方模式），使 `/ban`、`/bc`、`/round` 等高危指令仅对指定运维人员开放，不依赖群管理员头衔。
5. **MySQL 最小权限与本机绑定**
   - MySQL 服务端推荐在 `my.ini` / `my.cnf` 中设置 `bind-address=127.0.0.1` 与 `mysqlx-bind-address=127.0.0.1` 阻断公网探测；
   - 游戏服插件连接串使用独立低权限数据库账号（仅授予 `PlayerData` 的 `SELECT, INSERT, UPDATE` 与 `BanPlayerData` 的 `SELECT`）。
6. **密钥与运行数据严禁入库**
   - 所有线上密码、AppSecret、运维令牌与连接串仅写入被 `.gitignore` 忽略的 `appsettings.Local.json`、环境变量或 `data/` 目录，切勿写入受 Git 追踪的配置文件。

---

## 二、从源码编译与运行测试

仓库通过 `global.json` 锁定 **.NET 8 SDK** 工具链，且 `NuGet.Config` 仅依赖官方公开包源。

### 1. 构建并打包 `Server_Qcha.Bot` 与 `Server_Qcha.Daemon`

在仓库根目录执行官方打包脚本即可生成与 GitHub Release 结构一致的自包含发布目录（目标输出目录执行前需不存在）：

```powershell
# Windows x64 自包含发布包
./bot/scripts/Publish-Release.ps1 -Runtime win-x64 -OutputDirectory dist/bot-win-x64

# Linux x64 自包含发布包
./bot/scripts/Publish-Release.ps1 -Runtime linux-x64 -OutputDirectory dist/bot-linux-x64
```

打包产物根目录包含 `Server_Qcha.Bot`、`Server_Qcha.Daemon`、`appsettings.json`、`appsettings.Example.json`、`wwwroot/` 面板前端资源，所有运行时 DLL 收敛于 `runtime/` 子目录。

### 2. 编译 LabAPI 游戏服务端插件（`server-labapi/`）

为避免在开源仓库中分发闭源游戏程序集，编译插件前需将环境变量 `SCPSL_REFERENCES` 指向本机通过 SteamCMD 安装的专用服务器 `SCPSL_Data/Managed` 目录：

```powershell
# 指向稳定版或 SCP:SL 15.0 Public Beta 的 Managed 目录（请分别编译到干净环境，避免混用 DLL）
$env:SCPSL_REFERENCES = "C:\Program Files (x86)\Steam\steamapps\common\SCP Secret Laboratory Dedicated Server\SCPSL_Data\Managed"

dotnet restore server-labapi/Server_Qcha.csproj
dotnet build server-labapi/Server_Qcha.csproj -c Release
```

- 当 `SCPSL_REFERENCES` 指向常规稳定版游戏服时，通过官方 `Northwood.LabAPI` (`1.1.7`) NuGet 包编译；
- 当指向 **SCP:SL 15.0 Public Beta** 时，项目自动识别并引用随服自带的 `LabApi` (`1.2.0`) 与 `Northwood.SCPSL.dll`。

### 3. 执行单元测试与受控数据库集成测试

默认单元测试无需任何数据库或密钥即可在干净环境通过：

```powershell
cd bot
dotnet test tests/Server_Qcha.Bot.Tests/Server_Qcha.Bot.Tests.csproj -c Release
```

真实 MySQL 只读连通测试（`LiveDatabaseTests`）默认自动 `Skip`；仅在显式注入环境变量 `QCHA_RUN_LIVE_DB_TESTS=1` 与**专用只读测试库**连接串 `QCHA_TEST_MYSQL_CONNECTION_STRING` 时才会执行。

---

## 三、CI/CD 与自动化发布体系（`.github/`）

- **持续集成（`ci.yml`）**：在推送 `main`、发起 PR、手动触发及每周一北京时间 10:00 自动运行，跨 Windows 与 Linux 双平台验证共享协议、TCP 监听回归测试、主程序与守护进程构建以及轻量 `Server_Qchat_API` 编译（测试报告保留 14 天）。
- **自动化打包与冒烟校验（`Release packages`）**：推送 `vX.Y.Z` 或 `vX.Y.Z-beta.N` 标签时，流水线在校验版本号一致性后自动构建 `win-x64` 与 `linux-x64` 自包含 ZIP 包，**并在 Runner 内真实拉起守护进程与 Bot 验证健康检查接口及 `wwwroot/` 静态资源**，验证通过后连同 LabAPI 插件 ZIP 一并上传至 GitHub Release 草稿（Draft），由维护者审阅发布说明后正式公开。
- **依赖巡检（Dependabot）**：每周一定期检查 GitHub Actions 与全部 NuGet 依赖组并发起 PR，经 CI 全绿后人工合入。

---

## 四、旧版 EXILED 插件迁移至 LabAPI 指南

自 `v2.4.4-beta.3` 起，项目已停止维护和发布旧版 EXILED 插件（`server/` 仅作为历史归档保留）。从旧版迁移至 LabAPI（`server-labapi/`）只需 3 步：

1. **移除同端口旧版 EXILED 插件**：删除 `EXILED/Plugins/` 下旧的 `Server_Qcha.dll`，**切勿在同一游戏服端口同时加载 EXILED 版与 LabAPI 版 `Server_Qcha`**（会导致端口与客户端指令注册冲突）。
2. **部署 LabAPI 插件与依赖**：按 [LabAPI 插件与 MySQL](https://github.com/jikekei/Server_Qchat/wiki/LabAPI-Plugin-and-MySQL) 将新版 `Server_Qcha.dll` 与 `dependencies/`（含 `0Harmony.dll`）放入对应 `LabAPI/` 目录。
3. **直接平滑复用原配置**：LabAPI 版同样采用下划线 YAML 命名约定（`UnderscoredNamingConvention`），首次启动生成 `LabAPI/configs/<端口>/Server_Qcha/config.yml` 后，原有的 `tcp_port`、`bot_ip`、`bot_port`、`auth_token` 等键值可原封不动迁入，**`Server_Qcha.Bot` 端无需修改任何通信协议配置**（注意插件启用开关改由同目录 LabAPI 原生的 `properties.yml` 控制）。
