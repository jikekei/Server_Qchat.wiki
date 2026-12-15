<div align="center">
  <img src="https://raw.githubusercontent.com/jikekei/Server_Qchat/main/assets/readme/doc-components.svg" width="100%" alt="Server_Qchat_API 轻量无插件查服版">
</div>

# 轻量级无插件查服机器人（`Server_Qchat_API`）

`Server_Qchat_API` 是本仓库提供的**独立轻量级查服分支**，专为**仅需在 QQ 群内快捷查询 SCP: Secret Laboratory 服务器在线人数**、且不希望在游戏服务端安装任何插件或开放额外通信端口的服主与玩家社群设计。

---

## 一、版本选型对比：`Server_Qchat_API` vs `Qridge` 完整版

| 对比维度 | `Server_Qchat_API`（轻量查服版） | `Server_Qcha / Qridge`（完整运维版） |
| --- | --- | --- |
| **核心定位** | 纯群聊在线人数秒查，零侵入免维护 | 全栈服务器守护托管、Web 运维面板、游戏内热管理与深度群服联动 |
| **游戏服务端插件** | **无需安装任何插件**（通过公共列表 API 查询） | 需安装 `Server_Qcha.dll`（LabAPI 插件） |
| **进程守护与 SteamCMD 更新** | 不含 | 内置 `Server_Qcha.Daemon` 独立守护、内存回收与 SteamCMD 暂存更新 |
| **Web 运维面板** | 不含 | 内置响应式 Web 控制台、RBAC 多账号、游戏管理员可视化配置与审计 |
| **QQ 群指令范围** | 触发关键词（默认 `cx`）汇总查询多服人数 | `cx`、`info`、`#1` 玩家详情、`/bd` 绑定、`/me` 战绩、`/bc`、`/ban`、`/round` 及 `.ac` 报警 |
| **QQ 协议接入** | OneBot 11 正向 WebSocket（NapCatQQ / Lagrange / LLOneBot） | 双引擎：腾讯官方 QQ 机器人 (OpenAPI v2) + NapCatQQ (OneBot 11) |
| **资源占用与部署耗时** | 内存 `< 30 MB`，**1 分钟开箱即用** | 中等，适合正式服务器日常主力运维 |

---

## 二、快速部署步骤

### 第一步：准备运行环境与 NapCatQQ
1. **运行环境**：Windows 10/11/Server 2016+ 或 Linux（x64 / arm64），安装 `.NET 6.0` 或 `.NET 8.0` Runtime，且机器网络可正常访问 `https://api.scplist.kr/`。
2. **启用正向 WebSocket**：在 NapCatQQ 的 OneBot 11 网络配置（`config/onebot11_<QQ号>.json`）中开启本地 `6700` 端口正向 WS 监听：

```json
{
  "ws": {
    "enable": true,
    "host": "127.0.0.1",
    "port": 6700
  }
}
```

### 第二步：编辑 `Server_Qchat_API/appsettings.json`

填入正向 WebSocket 地址、群聊触发关键词以及您的服务器在 SCPSL 官方公共列表中的数字 **Server ID**（通常为 5 位数字，如 `31146`）：

```json
{
  "App": {
    "WsBaseUri": "ws://localhost:6700",
    "CommandKeyword": "cx",
    "DefaultServers": [ 31146, 31150, 31160 ]
  }
}
```

| 参数路径 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `App:WsBaseUri` | `string` | `"ws://localhost:6700"` | OneBot 11 正向 WebSocket 服务端地址 |
| `App:CommandKeyword` | `string` | `"cx"` | 群聊触发关键词（不区分大小写，包含匹配） |
| `App:DefaultServers` | `int[]` | `[]` | 默认并发查询的服务器列表 ID（支持无人值守直接载入） |

> [!TIP]
> 支持使用 `SERVER_QCHAT_API_` 前缀的环境变量覆盖任意配置项，例如：`SERVER_QCHAT_API_App__WsBaseUri=ws://127.0.0.1:6700`。

### 第三步：启动与群内验证

1. 运行 `Server_Qchat_API.exe`（或 `dotnet run --project Server_Qchat_API -c Release`）；
2. 控制台提示输入查询 ID 时：
   - 若已配置 `DefaultServers`，**直接按回车**即可载入默认列表（亦可直接挂后台静默运行）；
   - 若需临时查指定服，输入以 `*` 或 `,` 分隔的数字 ID（如 `31146*31150`）并回车。
3. 在机器人所在的任意 QQ 群发送 `cx`，机器人即刻并发拉取并在群内回复：

```text
当前 - 1服
在线人数：18

当前 - 2服
在线人数：24

当前 - 3服
在线人数：0
```

---

## 三、常见排错

- **控制台循环提示 `WebSocket connect/run failed; retrying in 3s`**：
  程序内置了 3 秒断线自愈重连机制；出现此提示说明 NapCatQQ 尚未启动、未开启正向 WebSocket `ws.enable: true`，或端口与 `WsBaseUri`（默认 `6700`）不一致。
- **群内发送 `cx` 无响应或人数有约 1 分钟延迟**：
  请确认机器人账号在群内未被禁言，且宿主机访问 `https://api.scplist.kr/` 未超时；公共列表节点本身存在约 1 分钟的数据刷新缓存窗口，属于正常现象。如需**零延迟实时人数、在线玩家列表与远程控服**，请升级使用完整的 **[Qridge 运维体系](https://github.com/jikekei/Server_Qchat/wiki/Quick-Start)**。
