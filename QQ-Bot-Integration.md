<div align="center">
  <img src="https://raw.githubusercontent.com/jikekei/Server_Qchat/main/assets/readme/doc-guides.svg" width="100%" alt="QQ 机器人与群服联动指南">
</div>

# QQ 机器人双引擎接入与群服联动大全

**Server_Qcha (Qridge)** 内置统一的群服指令分发总线，原生支持 **腾讯 QQ 官方机器人开放平台（OpenAPI v2）** 与社区广泛使用的 **NapCatQQ（OneBot 11）** 双引擎，甚至支持 `Both` 双轨并行或在线零宕机热切换。

---

## 一、双引擎方案选型对比

| 对比维度 | 方案 A：QQ 官方机器人 (OpenAPI v2) | 方案 B：NapCatQQ (OneBot 11) |
| --- | --- | --- |
| **通信协议** | 腾讯官方 HTTPS OpenAPI v2 + 官方 WebSocket | OneBot 11 标准正向 WebSocket（默认端口 `6700`） |
| **账号风控与合规性** | **零封号风险**，腾讯官方开放接口，长期稳定 | 基于第三方 NTQQ 客户端框架，受客户端风控影响 |
| **群内触发方式** | 群聊中需 **`@机器人 <指令>`**（私聊无需 `@`） | 群内直接发送文本指令（如 `cx`、`#1`），无需 `@` |
| **官方快捷指令面板** | 支持一键同步生成聊天框 `/v2/panels` 菜单，管理指令自动 `only_admin` 隐藏 | 无官方客户端菜单面板 |
| **长文本与频控处理** | 自动托管 `msg_id` / `msg_seq` 被动回复配额，超出 `MaxTextLength` 自动智能分段 | 限制宽松，单条直发长文本 |
| **推荐场景** | 大型公服社区、追求永久稳定免维护的正式群 | 偏爱免 `@` 秒回体验、已有 OneBot 插件生态的社群 |

---

## 二、方案 A：接入腾讯 QQ 官方机器人（推荐合规方案）

### 1. 开放平台准备
1. 登录 [腾讯 QQ 开放平台 (q.qq.com)](https://q.qq.com/) 创建机器人应用，开启群聊与单聊消息场景；
2. 复制机器人的 **`AppId`** 与 **`ClientSecret`（AppSecret）**；
3. 若机器人尚未全量上线发布，请在开放平台后台将测试 QQ 群与测试成员添加至**沙箱配置**中。

### 2. 编辑 `appsettings.Local.json`

```json
{
  "Bot": {
    "Mode": "Official"
  },
  "OfficialQq": {
    "ApiBase": "https://api.bot.qq.com",
    "AppId": "102xxxxxx",
    "ClientSecret": "在此填写开放平台生成的ClientSecret",
    "Sandbox": false,
    "Intents": 33554432,
    "MaxTextLength": 800,
    "AllowActivePush": false,
    "AdminOpenIds": [
      "管理员A的UserOpenId"
    ],
    "AllowedGroupOpenIds": [],
    "AcTargetGroupOpenId": "接收游戏内ac报警的目标群GroupOpenId"
  }
}
```

> [!TIP]
> **官方快捷指令面板（`/v2/panels`）一键同步**
> 启动后登录 Web 运维面板，在机器人设置页点击 **「同步指令面板」**，系统会自动将所有标准指令裁剪为符合腾讯字数规范的结构化菜单注册到开放平台，且 `/bc`、`/round`、`/ban`、`/setadmin` 等敏感管理指令会自动标记 `only_admin: true`，普通群员在输入框菜单中完全不可见。

---

## 三、方案 B：接入 NapCatQQ（OneBot 11 正向 WebSocket）

### 1. 配置 NapCatQQ 服务端
在 NapCatQQ 的网络配置中添加并启用 **WebSocket 服务器（正向 WS）**：
- Host：`127.0.0.1`（同机部署强烈建议仅绑定本地回环）
- Port：`6700`

### 2. 编辑 `appsettings.Local.json`

```json
{
  "Bot": {
    "Mode": "NapCat",
    "AllowedGroupIds": [ 123456789 ],
    "AdminUserIds": [ 10001, 10002 ],
    "NotifyGroupIds": [ 123456789 ],
    "NotifyPrivateUserIds": [ 10001 ],
    "AcTargetGroupId": 123456789
  },
  "GoCqHttp": {
    "WsBaseUri": "ws://127.0.0.1:6700",
    "ReconnectDelaySeconds": 5,
    "MaxReconnectDelaySeconds": 30
  }
}
```

> [!IMPORTANT]
> **管理员权限白名单安全机制（`AdminUserIds` / `AdminOpenIds`）**
> - **强烈建议显式填写 `AdminUserIds`（NapCat）或 `AdminOpenIds`（官方）**！一旦配置了该名单，系统**严格只认名单内的用户**执行管理指令，即使群主或群管理员不在名单内也无法越权执行，且 `NotifyPrivateUserIds` 通知名单不会自动获得管理权限。
> - 当名单留空 `[]` 时，系统兼容旧版判定（群主与群管理员可执行，NapCat 模式下私聊通知名单用户可执行），并在启动日志中打印安全提醒。

---

## 四、Web 面板在线无缝热切换引擎

在 Web 面板的「机器人管理 / 系统设置」中：
1. 可实时查看当前引擎连接状态、重连次数与响应健康度；
2. 随时在下拉框中切换运行模式：**`NapCat`** / **`Official`** / **`Both`（双引擎同时在线）** / **`None`（仅使用 Web 面板）**；
3. 点击保存后后台自动平滑断开旧连接并初始化新引擎，持久化写入 `data/bot-settings.json`，**全程无需重启 `Server_Qcha.Bot` 进程**。

---

## 五、QQ 联动指令速查大全

> 注：使用 **QQ 官方机器人** 在群聊触发时，请在指令前加上 `@机器人 `（例如 `@Qridge机器人 cx`）；私聊与 NapCat 模式直接发送指令文本即可。

### 1. 全体玩家可用指令

| 指令格式 | 功能说明 | 示例 | 响应亮点 |
| --- | --- | --- | --- |
| `help` 或 `/help` | 查看当前所有可用指令列表 | `help` | 返回分类排版清晰的指令速查说明 |
| `cx` 或 `/cx` | 汇总查询所有服务器的在线人数 | `cx` | 过滤 `Dedicated Server` 假人；自 `v2.4.3` 起**自动隐藏无人空服**，全服均无人在线时友好返回暖服提示 |
| `info` 或 `/info` | 查看各服当前对局详情与阵营态势 | `info` | 显示回合已进行时长（`hh:mm:ss`）、阵营存活分布与下一波支援刷新倒计时 |
| `#<服号>` | 穿透查看指定服务器在线玩家清单 | `#1` | 列出 1 号服当前全部在线玩家的昵称、角色、SteamID 与延迟 |
| `/bd <Steam64>` | 将本人 QQ 绑定至指定 17 位 Steam64 ID | `/bd 76561198000000000` | 需配置 MySQL；校验格式后写入 `PlayerData` 实现跨服身份互通 |
| `/me` | 查询本人绑定的历史战绩与游玩时长 | `/me` | 需配置 MySQL；汇总展示跨服累计在线时长、击杀与阵亡统计 |

### 2. 管理员专属运维指令

| 指令格式 | 功能说明 | 示例 | 执行效果 |
| --- | --- | --- | --- |
| `/bc <服号> <内容>` | 向指定服务器发送全服屏幕顶部广播 | `/bc 1 本局结束后将进行日常维护` | 该服全体在线玩家屏幕正上方弹出醒目公告 |
| `/round <服号>` | 重置并重新开始指定服务器当前回合 | `/round 1` | 下发 `rest` 指令（内置防误触保护：回合开局超过 60 秒默认拒绝重置） |
| `/ban <服号> <玩家ID> <时长> <原因>` | 踢出或封禁对局内的违规玩家 | `/ban 1 12 120m 恶意TK队友` | 通过命令通道即时封禁并踢出对应对局 PlayerId |
| `/setadmin <服号> <玩家ID> <组名>` | 为当局指定玩家临时赋予权限组 | `/setadmin 1 5 admin` | 快速在群内远程响应巡查需求（长期权限管理推荐使用 Web 面板「游戏管理员」模块） |

---

## 六、游戏内 `.ac` 一键实时报警联动

当服务器内出现疑似外挂、恶意卡 BUG 或需要服主紧急介入的情况，玩家无需切出游戏找群，只需在游戏内按 **`~`** 打开客户端控制台输入：

```text
.ac B层电梯口有人疑似开挂锁头，请管理速来核查！
```

系统将在 **50 毫秒级**完成线上线下双重告警闭环：

```mermaid
sequenceDiagram
  participant P as 游戏内玩家
  participant S as LabAPI 插件 (SCPSL)
  participant A as 同局在线管理员
  participant B as Server_Qcha.Bot
  participant Q as 目标 QQ 管理群

  P->>S: 控制台输入 .ac <举报/求助内容>
  par 游戏内即时广播
    S->>A: 全体拥有 RemoteAdmin 权限的在线管理员屏幕弹出 10 秒醒目告警
  and 后台异步 TCP 推送 (不阻塞游戏主线程)
    S->>B: 通知通道 (:10088) 发送带 HMAC 签名的 ac 事件包
    B->>Q: 立即推送含服务器名、举报人昵称、SteamID、时间与详情的告警消息
  end
```

> [!NOTE]
> 若游戏内输入 `.ac` 后管理群未收到推送，请核对：
> 1. `appsettings.Local.json` 中是否已填写 `Bot:AcTargetGroupId`（NapCat 模式群号）或 `OfficialQq:AcTargetGroupOpenId`（官方模式，且若需主动推送需开放平台具备主动消息权限 `AllowActivePush`）；
> 2. 游戏服插件 `config.yml` 中的 `bot_ip`、`bot_port`（默认 `10088`）与 `auth_token` 是否与 Bot 端完全一致。
