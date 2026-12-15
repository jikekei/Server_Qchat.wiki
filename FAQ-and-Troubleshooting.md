<div align="center">
  <img src="https://raw.githubusercontent.com/jikekei/Server_Qchat/main/assets/readme/doc-guides.svg" width="100%" alt="常见问题与故障排查手册">
</div>

# 常见问题与故障排查手册（FAQ）

本页按 **Web 运维面板**、**守护进程与 SteamCMD 更新**、**服务端插件与通信**、**QQ 机器人联动** 四大模块汇总高频问题与排查步骤。

---

## 一、Web 运维面板与账号登录

### Q1：本机访问 `127.0.0.1:8080` 正常，但手机或外部电脑无法打开面板？
按顺序排查以下三层网络：
1. **监听网卡绑定**：出于默认安全保护，`WebPanel:Host` 默认为 `"127.0.0.1"`（仅限宿主机本地访问）。如需局域网或公网访问，请在 `appsettings.Local.json` 中将其改为 `"0.0.0.0"`（或配合 Nginx / Caddy 反向代理）并重启 Bot。
2. **云服务器安全组**：登录阿里云、腾讯云、雨云等云厂商控制台，确认安全组**入站规则**已放行 `TCP 8080`（或反向代理的 `443`）。
3. **宿主机系统防火墙**：在 Windows Defender 高级安全防火墙或 Linux `ufw` / `firewalld` / `iptables` 中放行对应 TCP 端口。

### Q2：忘记管理员密码，或首次启动时没记下控制台随机密码怎么办？
1. 停止 `Server_Qcha.Bot`（独立守护模式下停止 Bot **不会影响运行中的游戏服**）；
2. 编辑 `appsettings.Local.json`，临时写入：
   ```json
   {
     "WebPanel": {
       "ResetBuiltInPasswordOnStartup": true
     }
   }
   ```
3. 重新启动 `Server_Qcha.Bot`，控制台会重新生成并打印新的 `admin` 随机密码；
4. 使用新密码登录面板并在「账号管理」中改为您的自定义强密码，然后**务必将 `ResetBuiltInPasswordOnStartup` 改回 `false`**，避免后续重启再次重置。

### Q3：团队多人同时登录或电脑+手机同时登录会互相“顶号”吗？
**不会。**
每个登录会话都由独立的随机加密令牌维护，支持电脑、平板和手机多端同时在线协同运维。只有当某账号执行了 **「修改密码」** 操作时，系统才会联动吊销该账号在其他所有设备上的旧会话，确保密码变更后旧凭证立即失效。

---

## 二、守护进程、进程托管与 SteamCMD 更新

### Q4：使用 Qridge 后还需要运行官方的 `LocalAdmin.exe` 吗？
**完全不需要，也不应同时对同一实例运行官方 LocalAdmin。**
`Server_Qcha.Daemon` 已从协议底层完整接管了 `-console`、`-id`、`-heartbeat` 原生控制台管道、标准流捕获与崩溃重启职责。直接将实例的 `ExecutablePath` 指向 `SCPSL.exe`（Windows）或 `SCPSL.x86_64`（Linux）即可。

### Q5：游戏服崩溃后，为什么自动重启了几次就停下不再重启了？
这是触发了守护进程的**滑动时间窗口防死循环熔断保护**：
- 默认在 `480 秒`（8 分钟）窗口期内最多允许连续自动重启 `4 次`；
- 如果服务端因配置文件语法错误、端口被占用或某插件启动即抛致命异常导致反复秒崩，熔断机制会主动暂停自愈，防止耗尽宿主机 CPU 和磁盘空间；
- 请前往 Web 面板「API 接口 / 历史日志」或打开本地 `localadmin-logs/<实例ID>/` 查看最新崩溃报错，修复根因后在面板手动点击「启动」即可恢复。

### Q6：为什么面板在线人数和 24h 折线图里没有把 `Dedicated Server` 算进去？
这是刻意设计的精准统计特性。部分 SCP:SL 版本会在服务端内部创建一个名为 `Dedicated Server` 的虚拟占位玩家实体，`Server_Qcha` 插件与采样器已在底层将其统一剔除，确保总览 KPI、折线图、玩家弹窗与 QQ 群 `cx` 回显 100% 反映真实人类玩家。

### Q7：执行 SteamCMD 在线暂存更新失败或切换后回退到了旧版本？
- **磁盘空间检查**：不停服暂存更新会在同级目录创建 `.qcha-staging` 与回滚备份，请确保磁盘剩余空间至少为服务端体积的 **2～3 倍**。
- **共用目录提示**：若多台游戏服共用同一个安装目录且磁盘无法创建暂存目录，任务会安全退出以免破坏运行中的其他实例。
- **自动回滚触发**：如果更新切换后，新版本在 `UpdateHealthCheckSeconds`（默认 `180 秒`）内退出或未上报主线程心跳（例如新版游戏与某个第三方插件不兼容导致卡死），守护进程会自动回滚至更新前的可用版本，保障线上业务不瘫痪。

---

## 三、游戏服插件、鉴权与权限热配置

### Q8：面板或机器人下发指令时报错 `Unauthorized` 或连接超时？
1. **核对 `AuthToken`**：确认 `appsettings.Local.json` 的 `SocketServer:AuthToken` 与游戏服 `LabAPI/configs/<端口>/Server_Qcha/config.yml` 中的 `auth_token` **完全一致**（区分大小写，注意 YAML 引号和首尾空格）。
2. **核对时间戳（防重放校验）**：跨机部署时，`v2|` HMAC 协议要求两台机器的系统 UTC 时间偏差不超过 **`±120 秒`**，请确保两端系统均已开启 NTP 自动对时。
3. **核对端口映射**：确认各服 `config.yml` 的 `tcp_port` 已填入 `SocketServer:Ports`，且跨机部署时游戏宿主机防火墙已向 Bot 主机放行该 TCP 端口，同时在 `config.yml` 填写了可达的 `connect_host`。

### Q9：游戏内按 `~` 输入 `.ac <内容>` 后，QQ 管理群没有收到报警？
1. 检查 Bot 配置中是否填写了正确的目标群标识：NapCat 模式检查 `Bot:AcTargetGroupId`（非 `0`），官方机器人模式检查 `OfficialQq:AcTargetGroupOpenId`（官方主动推送还需平台开通主动消息权限并开启 `AllowActivePush`）；
2. 检查插件 `config.yml` 中的 `bot_ip` 与 `bot_port`（默认 `10088`）是否指向 Bot 所在主机；
3. 跨机部署时，确认 Bot 端 `SocketServer:NotificationHost` 已设为 `"0.0.0.0"`，且防火墙已放行 `TCP 10088` 入站。

### Q10：打开面板「游戏管理员」提示需升级插件或保存热应用失败？
- 面板会通过 `game-admin-capabilities` 探测插件是否支持 `QGA1` 帧协议，请确保安装的是 `v2.2.0+`（推荐最新 `v2.4.x`）的 LabAPI 插件；
- 确认已将插件 ZIP 包内 `dependencies/` 目录下的 **`0Harmony.dll`** 放入对应版本的 LabAPI 依赖目录（15.0 测试服为 `LabAPI/dependencies/<端口>/`，稳定版 LabAPI 1.1.7 为 `LabAPI/plugins/<端口>/dependencies/`）。

---

## 四、QQ 机器人联动

### Q11：群里发指令机器人完全没反应？
- **若使用腾讯官方 QQ 机器人（`Official`）**：
  1. 根据腾讯官方平台规范，在群聊中触发指令**必须 `@机器人`**（如 `@机器人 cx`），私聊则无需 `@`；
  2. 若机器人仍处于开发沙箱阶段，请确认 `OfficialQq:Sandbox` 设为 `true`，且当前测试群已加入腾讯开放平台后台的沙箱白名单。
- **若使用 NapCatQQ（`NapCat`）**：
  1. 检查 NapCatQQ 是否已开启**正向 WebSocket 服务端**（默认 `ws://127.0.0.1:6700`），且 Web 面板机器人状态页显示已连接；
  2. 检查 `Bot:AllowedGroupIds`：若该数组非空，机器人仅响应白名单内的群号；
  3. 可在 Web 面板将运行日志级别在线热切换为 **`Debug`**，观察实时日志中是否收到 WebSocket 消息上报。
