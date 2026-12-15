<div align="center">
  <img src="https://raw.githubusercontent.com/jikekei/Server_Qchat/main/assets/readme/doc-reference.svg" width="100%" alt="运维 API 与底层通信协议">
</div>

# 运维 REST API、日志归档与底层通信协议

本页面向希望编写自动化运维脚本、接入外部监控大盘、拉取历史游戏日志归档，或开发自定义第三方工具对接 `Server_Qcha` 服务端插件的开发者与高级管理员。

---

## 第一部分：运维 REST API（`/api/ops/v1`）

### 1. 启用方式与多令牌鉴权（`v2.3.0+` / `v2.4.2+`）
1. 使用具备 `accounts.manage` 权限的管理员登录 Web 运维面板，进入 **「API 接口」** 模块并开启运维 API 总开关；
2. 在 **「令牌管理」** 中按外部系统用途创建独立的命名令牌（支持多令牌并存与随时单独吊销）；
3. **保存原文**：令牌明文仅在创建瞬间展示一次，`data/operations-api.json` 仅持久化令牌名称、标识与密码学哈希；
4. **控制权限开关**：「允许运维控制与机器人指令」开关控制令牌是否允许调用 `POST` 类的启停与机器人指令接口（所有控制请求及令牌增删操作均自动写入面板审计日志）。

**请求头规范**：
```http
Authorization: Bearer <你的运维令牌>
Content-Type: application/json
```

### 2. 接口清单（前缀 `/api/ops/v1`）

| HTTP 方法 | 相对路径 | 权限分类 | 功能说明 |
| --- | --- | --- | --- |
| `GET` | `/panel/logs` | 只读查询 | 获取当前 `Server_Qcha.Bot` 进程最近 2000 条运行日志 |
| `GET` | `/servers` | 只读查询 | 获取全部纳管服务器实例的运行状态摘要 |
| `GET` | `/servers/{id}` | 只读查询 | 获取指定实例（如 `main`）的详细运行状态 |
| `GET` | `/servers/{id}/logs?after=0&limit=500` | 只读查询 | 增量轮询实例内存环形缓冲实时日志（传入上次最后一条的 `seq`，单次上限 2000 行；`truncated=true` 表示需改读归档） |
| `GET` | `/log-servers` | 日志归档 | 返回托管服务器总数 `count` 及实例列表 `servers`（含 `id`、`name`、状态） |
| `GET` | `/servers/{id}/log-dates` | 日志归档 | 列出该实例存在归档日志的全部日期、每日文件数与总字节数（附带 `today` 与主机 `timeZone`） |
| `GET` | `/servers/{id}/log-files?date=today` | 日志归档 | 列出当日或指定 `yyyy-MM-dd` 的全部归档日志文件元数据 |
| `GET` | `/servers/{id}/archive?file=...&offset=0` | 日志归档 | 按字节/行偏移分页流式读取指定归档日志文件（使用响应中的 `next` 继续翻页直至 `more=false`） |
| `POST` | `/servers/{id}/start` | 运维控制 | 启动指定游戏服务器进程 |
| `POST` | `/servers/{id}/stop` | 运维控制 | 优雅停止指定游戏服务器进程 |
| `POST` | `/servers/{id}/restart` | 运维控制 | 优雅重启指定游戏服务器进程 |
| `POST` | `/bot/commands` | 运维控制 | 直接调用统一 QQ 机器人指令总线并同步返回完整回复文本（不会向 QQ 群外发） |

### 3. 通过 HTTP 执行 QQ 机器人指令示例

```bash
curl -X POST "http://127.0.0.1:8080/api/ops/v1/bot/commands" \
  -H "Authorization: Bearer YOUR_OPS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"command": "/cx"}'
```

> [!NOTE]
> 当调用 `/bd <Steam64>` 或 `/me` 等依赖调用者身份的指令时，JSON 请求体中需额外传入 `"senderId"`（NapCat 模式下传 QQ 号字符串，官方机器人模式下传用户的 `OpenID`）。

### 4. 游戏服原始文件日志归档规范

无论实时控制台设置了何种过滤级别，守护进程始终将采集到的完整 `stdout` / `stderr` 原始流按 UTF-8 落盘保存至：

```text
localadmin-logs/<实例ID>/<yyyy-MM>/<yyyy-MM-dd>/<HH-mm-ss-fffffff>-<随机标识>.txt
```

每天自动切分日期目录，每次游戏进程重启自动新建独立 `.txt` 文件；可通过 `LocalAdmin:LogExpirationDays` 配置过期自动清理天数（默认 `0` 永久保留）。

---

## 第二部分：Bot ↔ 游戏服插件双向 TCP 通信协议

如您希望编写第三方程序直接与 `Server_Qcha.dll` 交互，系统采用两条职责分离的 **TCP 短连接**通道：

| 通道名称 | 连接发起方向 | 默认端口 | 核心用途 |
| --- | --- | --- | --- |
| **通道一：命令通道** | `Bot → Plugin` | `10087`（冲突自动递增） | 查询人数/详情/玩家列表、广播、开局、重置回合、封禁踢人及 `QGA1` 权限读写 |
| **通道二：通知通道** | `Plugin → Bot` | `10088` | 插件启动注册 (`register`)、周期心跳 (`heartbeat`)、停服注销 (`unregister`)、`.ac` 实时求助推送 |

### 1. 命令通道 `v2|` HMAC-SHA256 鉴权封套

所有下行文本命令必须封装在 `v2|` 防重放签名封套中（旧版明文 Token 拼接已废弃）：

```text
v2|{unix秒时间戳}|{随机nonce}|{base64(hmac-sha256)}|{UTF-8命令正文}
```

- **签名计算**：以双方共享 `AuthToken` 的 UTF-8 字节为密钥，对 `"{unix秒}\n{nonce}\n{命令正文}"` 三行文本计算 `HMAC-SHA256` 并转为 Base64。
- **防重放窗口**：服务端校验时间戳偏差不得超过 **`±120 秒`**，且有效窗口内同一 `nonce` 严禁重复使用；校验失败立即返回 `Unauthorized`。
- **并发与帧保护**：每个插件监听器限制最多 32 个并发连接，普通入站命令帧上限 `300 KiB`。

#### 支持的基础文本命令集

| 命令原文 | 功能 | 备注 |
| --- | --- | --- |
| `cx` | 查询本服真实在线人数与在线管理数 | 自动剔除 `Dedicated Server` |
| `info` | 查询本服回合时长、阵营人数与下波刷新秒数 | 回合时长格式 `hh:mm:ss` |
| `list` | 获取在线玩家列表 | 返回玩家昵称与对局 ID |
| `start` | 强制开始回合 | 已开局时返回提示 |
| `rest` | 重启当前回合 | 开局超过 60 秒默认拒绝，防止误操作毁局 |
| `allrest` | 重启整个游戏服务器实例 | 触发服务端重启 |
| `bc&{内容}` | 发送 15 秒全服广播 | 全体玩家屏幕顶部展示 |
| `ychhe&{内容}` | 发送广播并同时锁定大厅 | 适合维护倒计时锁服 |
| `kick&{ID}&{原因}&{秒数}` | 按时长封禁或踢出指定对局玩家 | 即时执行惩处 |
| `game-admin-capabilities` | 探测游戏管理员扩展协议能力 | 支持热权限管理的插件返回 `QGA1` |

### 2. 游戏管理员扩展帧协议（`QGA1`）

由于 `config_remoteadmin.txt` 及权限节点映射 JSON 可能达到数百 KB，面板在读写游戏内管理员配置时，在同一个 `v2|` 鉴权封套外层套用带长度前缀的二进制帧：

```text
[ 4 字节 ASCII 魔数 "QGA1" ] + [ 4 字节大端序 UInt32 正文字节长度 ] + [ UTF-8 编码的 v2|...|game-admin&{JSON} ]
```

- **单帧上限**：响应最高支持 **`2 MiB`**（面板下行请求限制 `256 KiB`），与传统短文本命令在同一 TCP 端口无缝共存。
- **原子事务保证**：插件在修改管理员配置文件前会先写入持久化事务日志，校验配置版本冲突（乐观锁），并在落盘后通过 Harmony 热刷新内存权限树；若中途宿主机断电或崩溃，下次启动自动依据事务日志回滚。

> 更完整的 Python / C# / Node.js 调用代码示例与通知通道 JSON Schema，请参阅仓库内的 [communication-protocol.md](https://github.com/jikekei/Server_Qchat/blob/main/docs/zh-CN/reference/communication-protocol.md)。
