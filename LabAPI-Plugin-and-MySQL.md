<div align="center">
  <img src="https://raw.githubusercontent.com/jikekei/Server_Qchat/main/assets/readme/doc-components.svg" width="100%" alt="LabAPI 服务端插件与 MySQL 数据库集成">
</div>

# LabAPI 服务端插件与 MySQL 数据库集成

`Server_Qcha.dll` 是驻留在 **SCP: Secret Laboratory** 专用服务器内部的轻量级桥接插件，负责打通游戏服与 `Server_Qcha.Bot` 之间的双向 TCP 通信、在线热应用 `config_remoteadmin.txt` 管理员权限、过滤 `Dedicated Server` 虚拟假人，以及对接 MySQL 实现跨服战绩统计与实时数据库封禁。

> [!IMPORTANT]
> **全面转向官方 LabAPI 插件生态**
> 自 `v2.4.4-beta.3` 起，项目**仅支持并发布 Northwood 官方 LabAPI 插件**，停止维护和分发旧版 EXILED 插件。如果您正从旧版 EXILED 升级，请先移除同一端口下的旧版 EXILED `Server_Qcha.dll`，避免双插件冲突（配置文件 `config.yml` 键名 100% 兼容，可直接复用）。

---

## 一、游戏版本与插件包对照表

不同 SCP:SL 版本的底层程序集与 LabAPI 依赖目录位置有所区别，请严格按您的游戏服分支选择对应发行包：

| 游戏服务端版本 | 对应 LabAPI 版本 | 推荐下载的插件 ZIP 包 | `Server_Qcha.dll` 放置路径 | 包内 `dependencies/` DLL 放置路径 |
| --- | --- | --- | --- | --- |
| **SCP:SL 15.0 Public Beta** | 随服内置 LabAPI `1.2.0` | `Server_Qcha-LabAPI-scpsl-15-public-beta-*.zip` | `LabAPI/plugins/<端口>/` | **`LabAPI/dependencies/<端口>/`** |
| **常规稳定版 SCP:SL (14.x)** | LabAPI `1.1.7` | `Server_Qcha-LabAPI-v2.4.0.zip`（或同版附件） | `LabAPI/plugins/<端口>/` | **`LabAPI/plugins/<端口>/dependencies/`** |

- **系统基础目录位置**：
  - **Windows**：`%APPDATA%\SCP Secret Laboratory\LabAPI\`
  - **Linux**：`~/.config/SCP Secret Laboratory/LabAPI/`
- **关键依赖提醒**：务必将同一 ZIP 包内 `dependencies/` 目录下的所有 DLL（尤其是游戏管理员热生效所必需的 **`0Harmony.dll`** 以及 MySQL 连接驱动）一并部署到上表指定位置，切勿混用不同构建版本的依赖包。

---

## 二、多服按端口部署与配置步骤

假设您在同一台宿主机上运行 `7777`（1服）与 `7778`（2服）两个实例：

1. **按端口隔离放置插件**：
   - 分别将 `Server_Qcha.dll` 放入 `LabAPI/plugins/7777/` 与 `LabAPI/plugins/7778/`（及对应端口依赖目录）。
2. **首次启动生成配置**：
   - 启动两台游戏服，LabAPI 会分别生成：
     - `LabAPI/configs/7777/Server_Qcha/config.yml`（及 `properties.yml`）
     - `LabAPI/configs/7778/Server_Qcha/config.yml`（及 `properties.yml`）
   - *注：插件启用开关由同目录 LabAPI 原生的 `properties.yml` 中 `is_enabled: true` 控制。*
3. **差异化分配 `tcp_port`**：
   - **1服 (`7777`)**：`tcp_port: 10087`，`server_name: "1号主服"`
   - **2服 (`7778`)**：`tcp_port: 10089`，`server_name: "2号娱乐服"`
   - *（即使多服误配了相同起始端口，插件也具备端口占用自动 `+1` 向上探测并向 `10088` 通知通道动态上报实际端口的自愈能力，但生产环境仍推荐显式固定不同端口，并填入 Bot 端 `SocketServer:Ports` 列表）。*
4. **统一鉴权密钥**：
   - 所有游戏服的 `auth_token` 与 `bot_ip` / `bot_port` (`10088`) 均指向 `Server_Qcha.Bot`，且 `auth_token` 与 `SocketServer:AuthToken` 完全一致。

```yaml
# LabAPI/configs/7777/Server_Qcha/config.yml 示例
tcp_port: 10087
ip: 127.0.0.1
server_name: 1号主服
content_text: ""
display_mode: 2
bot_ip: 127.0.0.1
bot_port: 10088
auth_token: 请填写与Bot端完全一致的24位以上强随机密钥
sort_order: 1
connect_host: ""
debug: false
database_connection_string: ""
database_player_stats_enabled: true
```

---

## 三、MySQL 玩家统计与跨服数据库封禁（`v2.4.0+`）

当您的社区运营多台服务器时，接入同一个 MySQL 数据库即可打通 **QQ 绑定（`/bd`）**、**跨服生涯战绩查询（`/me`）** 与 **全服秒级联动封禁**。

### 1. 初始化数据表（兼容幻梦银河表结构）
1. 在 `Server_Qcha.Bot` 的 `appsettings.Local.json` 中配置 `MySql:ConnectionString`；
2. 登录 Web 运维面板，进入 **「数据库管理」**，首次部署可直接点击 **「初始化数据库表」** 自动创建 `PlayerData` 与 `BanPlayerData` 表（若您已有幻梦银河体系数据库，可直接无缝复用原表！）。

### 2. 为游戏服插件配置最小权限数据库账号
出于纵深防御原则，建议在 MySQL 中为游戏服插件创建专用低权限账号（如 `qcha_game`），仅授予：
- `PlayerData` 表的 `SELECT, INSERT, UPDATE` 权限；
- `BanPlayerData` 表的 `SELECT` 权限。

随后在各服插件的 `config.yml` 中填入：

```yaml
database_connection_string: "Server=127.0.0.1;Port=3306;Database=scpsl;User ID=qcha_game;Password=专用强密码;"
database_player_stats_enabled: true
```

### 3. 运行机制说明
- **多服战绩增量累加与隐私合规**：玩家昵称、累计在线时长、击杀数与阵亡数自动增量写入 `PlayerData`；对于开启了游戏客户端 **「请勿追踪（Do Not Track / DNT）」** 标记的玩家，插件严格遵守隐私规范，不记录统计数据。若同服已安装其他写入同一张 `PlayerData` 表的统计插件，可将 `database_player_stats_enabled` 设为 `false`，仅保留数据库封禁巡检。
- **全服实时数据库封禁**：管理员在 Web 面板「数据库管理」中按完整账号 ID（如 `76561198000000000@steam`）添加封禁后，各游戏服插件会在**玩家进服瞬间及在线巡检时实时核对有效封禁（以数据库服务器统一时间为准），通常在 5 秒内自动踢出命中封禁的在线玩家**；在面板中解除或到期后即可立即恢复进服。

---

## 四、MySQL 每日自动备份与一键手动备份（`v2.4.3+`）

为了保障社区珍贵的玩家绑定与战绩数据资产安全，`Server_Qcha.Bot` 内置了零依赖的数据库自动归档引擎：

- **自动调度与补跑机制**：
  - 配置 `MySql:ConnectionString` 后，默认在宿主机本地时间**每天凌晨 `03:00`** 自动执行一次热备份；
  - 若 `03:00` 时 Bot 未运行，当天稍后启动 Bot 时会**自动检测并补跑当日备份**；若导出遇到瞬时网络失败，每 15 分钟自动重试。
- **免装环境（自动拉取 `mysqldump`）**：
  - 备份优先调用系统 `PATH` 中兼容的 `mysqldump`；
  - 若 Windows 或 Linux x64 宿主机未安装 MySQL 客户端工具，首次备份时系统会自动从 MySQL 官方 CDN (`cdn.mysql.com`) 下载官方客户端并缓存至 `data/tools/` 供后续永久复用（也可通过 `MySqlBackup:DumpExecutable` 手动指定路径）。
- **GFS 分级保留策略**：
  - 备份以高压缩比 `.sql.gz` 格式按实例与库名存放在 `data/mysql-backups/`（包含表结构、数据、视图与触发器）；
  - 系统自动保留 **最近 5 份日备份**、**最近 5 份月度首日备份**，以及**所有年度首日备份（永久保留不自动清理）**；
  - 管理员可随时在 Web 面板 **「数据库管理 → MySQL 备份」** 中查看归档清单或一键手动触发备份。
