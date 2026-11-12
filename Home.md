# AdGuard Home 助手 · 导航

OpenWrt / ImmortalWrt / iStoreOS 上的 LuCI 插件，把 AdGuard Home 的安装、DNS 接管和服务管理收进一个页面：装内核、接 DNS、看状态，三步完成。

> 插件只负责「装内核 + 接 DNS + 管服务」；过滤规则、查询日志、家长控制仍在 AdGuard Home 面板里操作。

---

## 快速开始

1. **安装插件**：到 [Releases](https://github.com/Ozero-top/luci-app-adguardhome-lite/releases) 下载对应安装包，在 LuCI「系统 → 软件包 → 上传安装包」上传；
2. **安装内核**：打开 **服务 → AdGuard Home 助手 → 概览**，点「安装/更新内核」；
3. **一键启用**：点「一键启用」，再用 **admin / admin123** 打开控制台。

跑通后建议到「基础设置」改掉默认面板密码。

---

## 下载与固件对应关系

同一台设备**只装其中一个**：

| 文件 | 适用固件 |
|---|---|
| `luci-app-adguardhome-lite_<版本>_all.ipk` | OpenWrt 23.05 / 24.10、ImmortalWrt、iStoreOS 等新版 LuCI |
| `luci-app-adguardhome-lite_<版本>-legacy_all.ipk` | OpenWrt 22.03 及更早的原生 Lua LuCI |
| `luci-app-adguardhome-lite_<版本>.run` | 离线自解压包，内含上面两个 ipk，自动选择 |
| `install.sh`（脚本安装） | OpenWrt / iStoreOS **25.12 及以后**（`apk` 包管理，装不了 `.ipk`） |

脚本安装（25.12 / apk 系统）：

```sh
curl -fsSL https://raw.githubusercontent.com/Ozero-top/luci-app-adguardhome-lite/main/install.sh | sh
```

完整安装说明、参数与卸载方式见
[README · 安装](https://github.com/Ozero-top/luci-app-adguardhome-lite/blob/main/README.md#安装)。

---

## 文档导航

| 想看什么 | 去哪里 |
|---|---|
| 项目介绍、功能特性、兼容性 | [README](https://github.com/Ozero-top/luci-app-adguardhome-lite/blob/main/README.md) |
| 安装包选择、上传安装、脚本安装、卸载回滚 | [README · 安装](https://github.com/Ozero-top/luci-app-adguardhome-lite/blob/main/README.md#安装) |
| 安装后逐项验证、SSH 深度检查 | [安装与使用说明 · 第 5 节](https://github.com/Ozero-top/luci-app-adguardhome-lite/blob/main/docs/安装与使用说明.md) |
| 四种 DNS 接管方式怎么选、链路走向 | [README · DNS 接管方式](https://github.com/Ozero-top/luci-app-adguardhome-lite/blob/main/README.md#dns-接管方式) |
| 排除接口 / 客户端（哪些设备不进 AdGuard Home） | [README · 排除接口与客户端](https://github.com/Ozero-top/luci-app-adguardhome-lite/blob/main/README.md#排除接口与客户端仅接管-53) |
| 常见故障（断网、解析失败、抢端口、面板打不开） | [安装与使用说明 · 第 9 节](https://github.com/Ozero-top/luci-app-adguardhome-lite/blob/main/docs/安装与使用说明.md) |
| 每个版本改了什么 | [安装与使用说明 · 版本记录](https://github.com/Ozero-top/luci-app-adguardhome-lite/blob/main/docs/安装与使用说明.md) 或 [Releases](https://github.com/Ozero-top/luci-app-adguardhome-lite/releases) |
| 从零上手的长文说明 | [博客 · AdGuard Home 助手](https://github.com/Ozero-top/luci-app-adguardhome-lite/blob/main/docs/博客-AdGuardHome-lite.md) |
| 自己构建 ipk | [README · 构建](https://github.com/Ozero-top/luci-app-adguardhome-lite/blob/main/README.md#构建) |

---

## DNS 接管方式速查

| 方式 | 链路 | 什么时候用 |
|---|---|---|
| **接管 53 端口**（默认、推荐） | 客户端 → 53 AdGuard Home → 1745 DNSMasq → Clash / WAN DNS | 想在 AdGuard Home 里看到每台设备的 IP、让所有查询都先过滤。装了 OpenClash 也能用 |
| OpenClash 前置 | 客户端 → Clash 7874 → 5335 AdGuard Home → 真实 DNS | 就是不想让 AdGuard Home 占 53。代价：来源全是 `127.0.0.1`，无法按设备统计 |
| DNSMasq 上游 | 客户端 → 53 DNSMasq → 5333 AdGuard Home → 上游 | 特殊场景，一般不用 |
| 仅面板 | 不接管 DNS | 只想用面板看统计、临时试水 |

装了 OpenClash 也**优先选「接管 53 端口」**：插件会建独立 nftables 链 `agh_dns_redirect`（优先级 -101），排在 OpenClash 的 DNS 劫持之前，把设备的 53 查询收回来交给 AdGuard Home。验证：

```sh
nft list chain inet fw4 agh_dns_redirect   # 应能看到 redirect to :53
```

---

## 常见问题（速答）

- **页面上的广告还在？** 路由器端只能按域名拦，页面内广告位、同域推广、追踪脚本要靠浏览器扩展。建议再装 AdGuard 扩展或 uBlock Origin。
- **停止服务后上不了网？** 点「停止并关闭自启」，插件会自动恢复 DNSMasq 原始设置。
- **忘记面板密码？** 到「基础设置」页底部「修改面板密码」重设。
- **Clash 停了就解析不了？** 「接管 53」链路里 DNSMasq 上游是 Clash 的 7874，Clash 必须开着，这是设计如此。
- **面板打不开 13800？** 确认插件服务在跑，端口没被防火墙拦；不要把 13800 映射到公网。

更多排查见
[安装与使用说明 · 第 9 节](https://github.com/Ozero-top/luci-app-adguardhome-lite/blob/main/docs/安装与使用说明.md)。

---

## 反馈

- 问题反馈：[Issues](https://github.com/Ozero-top/luci-app-adguardhome-lite/issues)
- 安全问题请勿公开提 Issue，按 [README · 安全建议](https://github.com/Ozero-top/luci-app-adguardhome-lite/blob/main/README.md#安全建议) 处理

> 本 Wiki 只做导航，功能细节以仓库文档为准；文档更新时不会重复维护两份。
