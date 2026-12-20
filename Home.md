# AdGuard Home 管理中心

OpenWrt / ImmortalWrt / iStoreOS 的 AdGuard Home LuCI 管理中心：安装、DNS 接管、过滤与看护一体化，支持三步上手、低侵入 DNS 接管。

`v1.3.13-20` ｜ GPL-3.0-or-later ｜ [Releases](https://github.com/Ozero-top/luci-app-adguardhome-lite/releases) ｜ [Issues](https://github.com/Ozero-top/luci-app-adguardhome-lite/issues) ｜ [AGH管理中心官网](https://agh.ozero.asia) ｜ [SmartDNS 组网设置说明](docs/DNS分流与代理组网方案.md)

> 插件负责安装、DNS 接管、过滤与统计；更细的高级项仍在 AdGuard Home 面板调整。

---

## 三步开始

| 步骤 | 做什么 | 位置 |
|---|---|---|
| 1 | 安装插件 | 新版 LuCI 上传 ipk；25.12 / apk 系统可用 `.apk` 或 `install.sh`；离线可用 `.run`（自动识别 opkg / apk，24.10 / 25.12 均可用） |
| 2 | 安装内核 | 服务 → **AdGuard Home 管理中心** → 概览 → 「安装/更新内核」 |
| 3 | 一键启用 | 概览 → 「一键启用」，再用 `admin` / `admin123` 打开 AGH 面板 |

首次登录后请到 **基础设置 → 插件设置** 修改默认密码。

安装方式与参数见 [[安装与升级]]，启用后的页面说明见 [[快速上手]]。

> Android 用户可下载 Release 中的 `AGHTools<版本>.apk`，支持路由器管理与手机端 DNS 过滤，见 [[功能说明]] 第 9 节。

---

## 最近更新

### 1.3.13-20

- **预置规则下载源自动选择**：过滤规则页新增「自动选择（推荐）」，并发探测 jsDelivr 多入口、GitHub 直连与反代，按耗时选最快源并缓存 24 小时；优先 IPv4，被劫持的反代自动排除。
- **更新失败自愈**：手动「更新规则」失败会重新探测并迁移预置列表后重试；切换下载源会显示实际命中的地址。
- **反代调整**：GitHub 反代默认改为 `ghproxy.net`，移除已停止解析的 `ghfast.top`。

### 1.3.13-19

- **界面视觉优化**：概览页改为状态横幅 + 拦截率表盘 + DNS 链路，全站统一圆角风格，统计支持自动刷新。

### 1.3.13-18

- **关停后断网修复**：关停 AdGuard Home 时主动清掉指向空端口的 Clash 劫持规则，不再需要关掉 Clash 才能恢复解析。
- **中断更短**：用「只删失效规则」替代重启 OpenClash，消除重建造成的 10~20 秒 DNS 中断。
- **自检更准**：恢复后等 DNSMasq 真正开始监听再探测，不再误报断网。

### 1.3.13-17

- **53 端口兜底**：关停收尾、开机自愈、延迟复查三处按客户端路径确认 53，必要时把 DNSMasq 拉回。
- **安全收紧**：YAML 写回先 `chmod 600`，导入备份只接受白名单选项，`yaml_get` 要求会话令牌。
- **汉化与配色**：修正 6 处与系统词表不一致的译法，主色与中性色改用 AdGuard Home 官方色板。

### 1.3.13-15

- **自定义规则模式**：过滤规则页可一键切换为「使用自定义规则」，删除预置档位列表、保留自建订阅，可随时切回。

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
- **Clash 共存**：`agh_dns_redirect` 链先收回 53 查询，劫持目标写 `:53`、`:1745` 或 `:7874` 都不影响过滤。是否经过 Clash DNS 取决于 Clash 的「DNS 转发」：开启时 DNSMasq 上游为 `127.0.0.1#7874`，未开启时直接走 WAN / ISP DNS，链路里没有 7874。
- **PassWall 共存**：无需关闭其 DNS 劫持，收回链用 `priority -102` 先接住查询，上游自动指向 PassWall 动态 DNS 端口。
- **低侵入**：停止或卸载时按原值恢复 DNSMasq，不写入公共 DNS。
- **按接口 / 客户端放行**：接管 53 时可排除指定接口与 IP/CIDR，交给 DNSMasq 直接应答。
- **DHCP DNS 自动下发**：接管 53 / PassWall 前置时，为所有启用 DHCP 的网段下发 option 6，访客 / IoT 使用各自网关地址；停止或卸载只移除插件写入的条目。
- **内置劫持兼容**：KuWrt / iStoreOS 的 DNSMasq 内置 `dns_redirect` 在接管时自动关闭，被固件重新开启时状态页会提示。

### 过滤与看护

- 订阅、自定义规则、安全搜索、浏览安全、成人内容拦截、家长控制、DoH 服务器拦截各自独立开关。
- 预置规则按内存 512MB / 1GB / 2GB+ 分三档（4 / 5 / 6 个分类列表），广告根域兜底。
- 看护进程由 procd 托管，内核异常退出 30 秒内自动恢复 DNSMasq。
- 配置保存前自动校验并留备份，失败自动回滚。

### 可观测与维护

- 概览状态横幅显示服务状态、DNS 链路、拦截率表盘与配置建议，统计每 2 秒刷新，切回页面立即刷新；查询日志支持筛选、搜索与翻页。
- 运行日志按类型分区，支持级别筛选与原因码；订阅更新单独记录。
- 只读「DNS 自检」：点「开始检测」后弹窗显示检查结果，覆盖内核、配置文件、进程、管理端口、DNS 查询与接管状态。
- 插件在线更新（跨版本更新说明、失败自动回滚）、强制重装与降级；旧版残留检测与一键清理。
- 暗色 / 浅色主题。

---

## 文档导航

| 页面 | 内容 |
|---|---|
| [[安装与升级]] | 固件与安装包对应关系、ipk / run / 脚本安装、在线更新、安装后检查 |
| [[快速上手]] | 三步启用、默认配置、界面地图、首次使用建议 |
| [[DNS 接管方式]] | 五种接管方式怎么选、Clash / PassWall 共存、排除接口与启动顺序 |
| [[功能说明]] | 概览、插件设置、DNS 解析、过滤规则、在线更新、自检与日志逐项说明 |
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
| 预置规则 | 按内存 512MB / 1GB / 2GB+ 启用 4 / 5 / 6 个分类列表；白名单默认添加但不启用 |
| 统计 / 查询日志 | 保留 30 天，查询日志只存内存 |
| DNS 缓存 | 开启，16MB，最小 TTL 0，乐观缓存关闭 |
| 加密上游 | 关闭（仅「Clash 前置」可开启） |
| DNSSEC / fallback | 关闭 |

---

## 适用范围

适用：OpenWrt 23.05 / 24.10、ImmortalWrt、iStoreOS 及基于新版 LuCI 的衍生固件；OpenWrt 22.03 及更早使用 `legacy` 包；25.12 起固件改用 apk，可用 `.apk` 安装包、`install.sh` 或离线 `.run`（`.run` 自动识别 opkg / apk，22.03–25.12 含 24.10 / 25.12 均可用）。

不适用：Docker、NAS、普通 Linux 发行版；LoongArch 架构暂不支持。

> 与旧版 `luci-app-adguardhome` 冲突，安装前请先卸载旧插件与 `luci-i18n-adguardhome-zh-cn`。脚本安装会自动检测并清理旧版残留，文件先备份到 `/etc/adguardhome_lite/legacy-backup-时间戳/`。

---

## 项目链接

- [README](https://github.com/Ozero-top/luci-app-adguardhome-lite/blob/main/README.md)
- [Releases](https://github.com/Ozero-top/luci-app-adguardhome-lite/releases)
- [预置规则仓库](https://github.com/Ozero-top/AdguardHome-Rrules)
- [Issues](https://github.com/Ozero-top/luci-app-adguardhome-lite/issues)
