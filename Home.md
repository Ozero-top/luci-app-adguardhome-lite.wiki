# AdGuard Home 管理中心

OpenWrt / ImmortalWrt / iStoreOS 的 AdGuard Home LuCI 管理中心：安装、DNS 接管、过滤与看护一体化，支持三步上手、低侵入 DNS 接管。

`v1.3.12-4` ｜ GPL-3.0-or-later ｜ [Releases](https://github.com/Ozero-top/luci-app-adguardhome-lite/releases) ｜ [Issues](https://github.com/Ozero-top/luci-app-adguardhome-lite/issues) ｜ [AGH管理中心官网](https://agh.ozero.top)- 

> 插件负责安装、DNS 接管、过滤与统计；更细的高级项仍在 AdGuard Home 面板调整。

---

## 三步开始

| 步骤 | 做什么 | 位置 |
|---|---|---|
| 1 | 安装插件 | 新版 LuCI 上传 ipk；25.12 / apk 系统运行 `install.sh` |
| 2 | 安装内核 | 服务 → **AdGuard Home 管理中心** → 概览 → 「安装/更新内核」 |
| 3 | 一键启用 | 概览 → 「一键启用」，再用 `admin` / `admin123` 打开 AGH 面板 |

首次登录后请到 **基础设置 → 插件配置** 修改默认密码。

安装方式与参数见 [[安装与升级]]，启用后的页面说明见 [[快速上手]]。

> Android 用户可下载 Release 中的 `AGHTools<版本>.apk`，支持路由器管理与手机端 DNS 过滤，见 [[功能说明]] 第 9 节。

---

## 最近更新

### 1.3.12-4

- **支持 PassWall2**：自动读取 PassWall2 的 DNS 端口（1.x 从 11400 起、2.x 从 2001 起），与 PassWall 共存时以 PassWall2 为准。
- **自动跟随更可靠**：切换 PassWall / PassWall2 或端口变化后，看护每 10 秒检查并自动重启 AdGuard Home 应用新上游，不再需要手动重启。
- **修复**：AdGuard Home 的 SIGHUP 不会应用上游 DNS 变更，之前切换插件后会持续解析失败。
- **界面**：运行状态的「DNS 接管」单行显示，不再撑高卡片。

### 1.3.12-1

- **三通道内核**：正式版 / 预发布版 / 旧版本；旧版本取上一条正式版本线（如 v1.0.0 之前为 v0.107.x），三条通道互不覆盖。
- **切换修复**：选预发布版却安装正式版、切换通道后缓存不刷新；预发布版不再被更高基版本的正式版覆盖。
- **旧版本兼容**：切旧版本时自动恢复兼容的配置备份，没有兼容备份则取消安装；每次换内核前先备份配置。
- **预检提示**：概览提前提示旧版本配置风险；没有可用旧版本时禁用安装按钮。

### 1.3.11-3

- **在线更新更安全**：插件更新与内核安装、设置保存、服务启停、密码修改、YAML 保存互斥；通用模式更新前快照插件文件，更新后校验文件、语法与启动状态，失败自动回滚。
- **升级弹窗**：显示从当前版本到最新版之间所有版本的更新说明，可查看完整 Release；支持 Esc 关闭、暗色适配，失败日志可手动关闭。
- **检测与网络**：检查超时缩短，离线保留上次结果并 10 分钟后再试；插件更新、插件检查与内核检查统一跟随 GitHub 反代。
- **DNS 接管**：「接管 53」校验 nft 收回规则，被清掉时自动重建；状态页提示 `dns_redirect` 被重新开启的情况。
- **DHCP DNS 下发**：所有启用的 DHCP 服务段自动下发 option 6，访客 / IoT 使用各自网关地址。
- **其它**：手动安装 ipk / apk 后立即刷新版本显示；通用模式更新前清理旧版遗留文件。

### 1.3.11-2

- **DNS 劫持兼容**：KuWrt / iStoreOS 25.12 的 DNSMasq 内置 `dns_redirect` 会抢在接管规则之前；启用「接管 53」「PassWall 前置」时自动关闭并记录，停止、切换或卸载时恢复。

### 1.3.11-1

- **DHCP DNS 自动下发**：启用「接管 53」或「PassWall 前置」时自动为 LAN 补 `6,路由器IP`，修复设备拿到 IP 却无法上网。

### 1.3.10-1

- 修复 LuCI 重新登录后误报「登录已过期」，失败自动取新令牌重试。
- 修复填写「不参与接管的客户端 IP/CIDR」保存报错（兼容层没有 `add_list`）。
- Android App 升到 AGHTools 1.3.10-1。

更早版本见 [[版本记录]]。

---

## 能力概览

### 安装与内核

- 自动识别 CPU 架构，从官方源下载正式版、预发布版或旧版本，进度实时可见。
- 多个 GitHub 反代与官方 CDN / 直连兜底，fake-IP 环境自动解析真实 IP。
- 面板选择的 GitHub 反代同样用于插件更新、插件版本检查与内核版本检查。
- 内核更新前备份配置并校验压缩包与可执行性，失败保留原内核。

### DNS 接入

- **五种方式**：接管 53、PassWall 前置、DNSMasq 上游、Clash 前置、仅面板；旧「Clash 串联」自动迁移。
- **Clash 共存**：`agh_dns_redirect` 链先收回 53 查询，劫持目标写 `:53`、`:1745` 或 `:7874` 都不影响过滤。
- **PassWall 共存**：无需关闭其 DNS 劫持，收回链用 `priority -102` 先接住查询，上游自动指向 PassWall 动态 DNS 端口。
- **低侵入**：停止或卸载时按原值恢复 DNSMasq，不写入公共 DNS。
- **按接口 / 客户端放行**：接管 53 时可排除指定接口与 IP/CIDR，交给 DNSMasq 直接应答。
- **DHCP DNS 自动下发**：接管 53 / PassWall 前置时，为所有启用 DHCP 的网段下发 option 6，访客 / IoT 使用各自网关地址；停止或卸载只移除插件写入的条目。
- **内置劫持兼容**：KuWrt / iStoreOS 的 DNSMasq 内置 `dns_redirect` 在接管时自动关闭，被固件重新开启时状态页会提示。

### 过滤与看护

- 订阅、自定义规则、安全搜索、浏览安全、成人内容拦截、家长控制、DoH 服务器拦截各自独立开关。
- 预置规则按内存 512MB / 1GB / 2GB+ 分三档（3 / 4 / 5 个分类列表），广告根域兜底。
- 看护进程由 procd 托管，内核异常退出 30 秒内自动恢复 DNSMasq。
- 配置保存前自动校验并留备份，失败自动回滚。

### 可观测与维护

- 概览四项统计，每 10 秒刷新；查询日志支持筛选、搜索与翻页。
- 运行日志按类型分区，支持级别筛选与原因码；订阅更新单独记录。
- 只读「DNS 自检」检查内核、进程、管理端口与本机 53 链路。
- 插件在线更新（跨版本更新说明、失败自动回滚）、强制重装与降级；旧版残留检测与一键清理。
- 暗色 / 浅色主题。

---

## 文档导航

| 页面 | 内容 |
|---|---|
| [[安装与升级]] | 固件与安装包对应关系、ipk / run / 脚本安装、在线更新、安装后检查 |
| [[快速上手]] | 三步启用、默认配置、界面地图、首次使用建议 |
| [[DNS 接管方式]] | 五种接管方式怎么选、Clash / PassWall 共存、排除接口与启动顺序 |
| [[功能说明]] | 概览、插件配置、DNS 解析、过滤规则、在线更新、自检与日志逐项说明 |
| [[常见问题]] | 安装、DNS、过滤、统计、更新相关高频问题 |
| [[排障手册]] | 断网、解析失败、面板打不开、更新失败的症状与命令 |
| [[卸载与回滚]] | 卸载、彻底清理、恢复 DNS、回滚旧版插件 |
| [[版本记录]] | 各版本主要变化 |

**推荐阅读顺序**：新装 → [[安装与升级]] → [[快速上手]]；使用 Clash / PassWall → [[DNS 接管方式]]；出现异常 → [[排障手册]]。

---

## 默认配置

| 项目 | 默认值 |
|---|---|
| 管理面板 | `0.0.0.0:13800` |
| 账号 / 密码 | `admin` / `admin123` |
| DNS 接管 | 接管 53 端口，DNSMasq 移到 `1745` |
| 上游 DNS | `127.0.0.1:1745` |
| 预置规则 | 按内存 512MB / 1GB / 2GB+ 启用 3 / 4 / 5 个分类列表；白名单默认添加但不启用 |
| 统计 / 查询日志 | 保留 30 天，查询日志只存内存 |
| DNS 缓存 | 开启，16MB，最小 TTL 0，乐观缓存关闭 |
| 加密上游 | 关闭（仅「Clash 前置」可开启） |
| DNSSEC / fallback | 关闭 |

---

## 适用范围

适用：OpenWrt 23.05 / 24.10、ImmortalWrt、iStoreOS 及基于新版 LuCI 的衍生固件；OpenWrt 22.03 及更早使用 `legacy` 包；25.12 起固件改用 apk，使用 `install.sh`。

不适用：Docker、NAS、普通 Linux 发行版；LoongArch 架构暂不支持。

> 与旧版 `luci-app-adguardhome` 冲突，安装前请先卸载旧插件与 `luci-i18n-adguardhome-zh-cn`。脚本安装会自动检测并清理旧版残留，文件先备份到 `/etc/adguardhome_lite/legacy-backup-时间戳/`。

---

## 项目链接

- [README](https://github.com/Ozero-top/luci-app-adguardhome-lite/blob/main/README.md)
- [Releases](https://github.com/Ozero-top/luci-app-adguardhome-lite/releases)
- [预置规则仓库](https://github.com/Ozero-top/AdguardHome-Rrules)
- [Issues](https://github.com/Ozero-top/luci-app-adguardhome-lite/issues)
