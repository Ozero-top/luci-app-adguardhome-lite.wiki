# AdGuard Home 管理中心

OpenWrt / ImmortalWrt / iStoreOS 的 AdGuard Home LuCI 管理中心：安装、DNS 接管、过滤与看护一体化，支持三步上手、低侵入 DNS 接管。

`v1.3.7-6` ｜ GPL-3.0-or-later ｜ [Releases](https://github.com/Ozero-top/luci-app-adguardhome-lite/releases) ｜ [Issues](https://github.com/Ozero-top/luci-app-adguardhome-lite/issues) ｜ [AGH管理中心官网](https://agh.ozero.top)- 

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

---

## 最近更新

### 1.3.7-6

- **预置规则三下载源**：jsDelivr（默认）/ GitHub 直连 / 自建备用 `agh.ozero.top`；切换后已有列表原地改到新源并立即重下，不新增列表、不留备份，失败自动换源重试。
- **移除手动更新**：切换下载源或档位本身就会立即重新下载，原「手动更新」按钮已删除，避免并发冲突。
- **日志可追溯**：每次切换下载源写入「运行日志 → 订阅更新日志」，保留最近 100 次。

### 1.3.7

- **插件在线更新**：页面内可选国内加速 / GitHub 直连，通用模式 / 安装包两种方式，实时进度与日志，失败自动回退。
- **强制更新 / 降级**：可重装当前版本或指定历史版本，更新前自动备份 UCI 配置。
- **家长控制保护**：开启前试拨，连不上拒绝；运行中每 30 秒探测，连不上自动关闭，避免全屋断网。
- **显示名统一**：插件显示名为 **AdGuard Home 管理中心**，包名、UCI 配置与路由保持不变。

更早版本见 [[版本记录]]。

---

## 能力概览

### 安装与内核

- 自动识别 CPU 架构，从官方源下载正式版或预发布版，进度实时可见。
- 多个 GitHub 反代与官方 CDN / 直连兜底，fake-IP 环境自动解析真实 IP。
- 内核更新前备份配置并校验压缩包与可执行性，失败保留原内核。

### DNS 接入

- **五种方式**：接管 53、PassWall 前置、DNSMasq 上游、Clash 前置、仅面板；旧「Clash 串联」自动迁移。
- **Clash 共存**：`agh_dns_redirect` 链先收回 53 查询，劫持目标写 `:53`、`:1745` 或 `:7874` 都不影响过滤。
- **PassWall 共存**：无需关闭其 DNS 劫持，收回链用 `priority -102` 先接住查询，上游自动指向 PassWall 动态 DNS 端口。
- **低侵入**：停止或卸载时按原值恢复 DNSMasq，不写入公共 DNS。
- **按接口 / 客户端放行**：接管 53 时可排除指定接口与 IP/CIDR，交给 DNSMasq 直接应答。

### 过滤与看护

- 订阅、自定义规则、安全搜索、浏览安全、成人内容拦截、家长控制、DoH 服务器拦截各自独立开关。
- 预置规则按内存 512MB / 1GB / 2GB+ 分三档（3 / 4 / 5 个分类列表），广告根域兜底。
- 看护进程由 procd 托管，内核异常退出 30 秒内自动恢复 DNSMasq。
- 配置保存前自动校验并留备份，失败自动回滚。

### 可观测与维护

- 概览四项统计，每 10 秒刷新；查询日志最近 20 条。
- 运行日志按级别筛选，每条带原因码；订阅更新单独记录。
- 只读「DNS 自检」检查内核、进程、管理端口与本机 53 链路。
- 插件在线更新、强制重装与降级；旧版残留检测与一键清理。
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
