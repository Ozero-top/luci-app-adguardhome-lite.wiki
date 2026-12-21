# DNS 接管方式

插件提供五种接管方式，在「基础设置 → 插件设置 → DNS 接管方式」切换。切换时会先恢复接管前的 DNSMasq 设置，再按新方式配置，不会叠加。

## 1. 五种方式

| 方式 | AdGuard Home | DNSMasq | 完整链路 | 适用场景 |
|---|---|---|---|---|
| **接管 53 端口**（默认） | 53 | 1745 | 客户端 → 53 AGH → 1745 DNSMasq → 上游（开启 Clash「DNS 转发」时为 7874 Clash DNS，否则 WAN / ISP DNS） | 想逐设备统计；装了 Clash、开着 DNS 劫持 / 转发也能用 |
| **PassWall 前置** | 53 | 1745 | 客户端 → 53 AGH → 11400 起 PassWall DNS → 分流 | 装了 PassWall、不想关它的 DNS 劫持，又想保留过滤与统计 |
| DNSMasq 上游 | 5333 | 53 | 客户端 → 53 DNSMasq → 5333 AGH → 自动上游 | 不想让 AGH 占 53，且没有程序抢 53 |
| Clash 前置 | 5335 | 53 | 客户端 → Clash 劫持 → 7874 Clash DNS → 5335 AGH → 真实 DNS | 不想让 AGH 占 53，不需要逐设备统计 |
| 仅面板 | 不接管 | 53 | 不接管 DNS，仅提供管理面板 | 先体验面板，或手动接管 |

### 怎么选

| 目标 | 推荐 |
|---|---|
| 逐设备统计、所有域名先过滤，同时保留 fake-IP 与分流 | 「接管 53」+ Clash DNS 劫持 / 转发 |
| 装了 PassWall，不想关闭它的 DNS 劫持 | 「PassWall 前置」 |
| 装了 OpenBox，DNS 接管保持「DNSMasq 转发」 | 「接管 53」（自动识别，无需额外设置） |
| 不使用 Clash / PassWall / OpenBox | 「接管 53」 |
| 不想让 AGH 占 53，也不在乎逐设备统计 | 「Clash 前置」 |
| 只想打开面板 | 「仅面板」 |

> 前置模式的上游必须是真实 DNS，不要让两方上游互相指向，否则形成查询环。

### DHCP DNS 自动下发

DNSMasq 被移到 1745 后不会自动向客户端下发 DNS。启用「接管 53」「PassWall 前置」时，插件会遍历所有启用的 DHCP 服务段，为每段补一条 `option 6`：

- 指向该网段自己的网关地址（LAN 用 LAN 地址，访客 / IoT 用各自接口地址），而不是统一用 LAN 地址；
- 跳过 `ignore=1` 的网段，以及已经手动配置过 `6,` 的网段；
- 地址变化时先撤旧值；只有实际发生变化才重启 dnsmasq；
- 停止、切换接管方式或卸载时，只移除插件自己写入的条目。

排查时对应 `uci get dhcp.<段名>.dhcp_option` 与 `adguardhome_lite.main.added_dhcp_option`。

---

## 2. 接管 53 + Clash（推荐组合）

Clash 开着 DNS 劫持和 DNS 转发时：

- **DNS 劫持**：把设备的 DNS 请求（包括设备自设的 `8.8.8.8`）收回路由器，部分固件写 `redirect to :53`，也有写 `:1745` / `:7874` 的；
- **DNS 转发**：把 DNSMasq 的上游改成 `127.0.0.1#7874`，交给 Clash DNS 解析。

完整链路：

```text
客户端 → Clash 劫持收回 53 → 53 AdGuard Home（过滤、记录真实设备 IP）
      → 1745 DNSMasq → 7874 Clash DNS（fake-IP、分流）→ 真实 DNS
```

> 没开「DNS 转发」时，DNSMasq 直接用它自己的上游（WAN / ISP DNS）解析，链路里**不会**出现 `7874`。用 `uci get dhcp.@dnsmasq[0].server` 可确认：有 `127.0.0.1#7874` 才说明查询交给了 Clash DNS。此时过滤与按设备统计照常，只是 fake-IP 与 Clash 分流规则对 DNS 不生效。

插件会写入独立的 `agh_dns_redirect` 链（`priority -101`），排在 Clash 规则之前，把局域网设备的 53 查询（IPv4 + IPv6）收回路由器 53 端口。所以 Clash 的劫持目标写 `:53`、`:1745` 还是 `:7874`，都不会跳过 AdGuard Home。每次应用都会实际校验规则是否存在，被防火墙重载或固件脚本清掉时自动重建。

> KuWrt / iStoreOS 25.12 的 DNSMasq 内置「DNS 劫持」（`dns_redirect`）以 `-105` 优先级运行，会抢在收回链之前。插件在「接管 53」「PassWall 前置」下会自动关闭并记录，停止、切换或卸载时恢复；若被固件或其它插件重新开启，状态页会提示重新保存当前接管方式。

开启「DNS 转发」时，过滤、逐设备统计、fake-IP 与分流可以同时保留；此时 Clash 必须保持运行（DNSMasq 上游指向 7874），停止会解析失败。未开启「DNS 转发」则不依赖 Clash DNS，但 fake-IP 与 Clash 的 DNS 分流不生效。

### 检查

```sh
nft list chain inet fw4 agh_dns_redirect
nft list chain inet fw4 dstnat | grep 'Clash DNS Hijack'
uci get dhcp.@dnsmasq[0].server    # 含 127.0.0.1#7874 表示已交给 Clash DNS
```

- 有 `agh_dns_redirect` 链且含 `redirect to :53`：正常；
- 没有该链且 Clash 劫持直接指向 `:7874`：查询会跳过 AdGuard Home，重新保存一次「接管 53 端口」；
- 面板提示「被 Clash 绕过」时同样按上面的方式处理，或改用「Clash 前置」。

---

## 3. PassWall 前置

PassWall 默认开着 DNS 劫持，会把局域网 53 查询收到自己的 DNS（端口从 `11400` 起动态分配）。选「PassWall 前置」不需要关闭它：

```text
客户端 → 53 AdGuard Home（过滤、记录真实设备 IP）
      → 127.0.0.1:<PassWall DNS 端口>（国内外分流）→ 真实 DNS
```

- 插件自建 `agh_dns_redirect` 链使用 `priority -102`，比 PassWall 的 `-101` 更靠前，53 查询先进入 AdGuard Home；
- 系统 DNSMasq 仍移到 `1745`，AdGuard Home 上游写成 `127.0.0.1:<端口>`，端口从 `/tmp/etc/passwall/var` 读取；
- 同样会自动为各 DHCP 网段下发 option 6（见上文「DHCP DNS 自动下发」）；
- PassWall 未启用时上游回退 `127.0.0.1:1745`，不会断网；
- 该模式不支持「排除接口 / 客户端」，排除的设备会直接落到 PassWall 劫持，有分流但不经过 AdGuard Home；
- PassWall 重启换了 DNS 端口时，概览会提示「上游未指向当前 PassWall DNS」，重新保存一次即可。

检查：

```sh
nft list chain inet fw4 agh_dns_redirect
```

看到 `redirect to :53` 即为正常；没有这条链时，重新保存一次对应的接管方式。

---

## 4. 排除接口与客户端（仅接管 53）

访客网络、IoT 网段或某台自建 DNS 的设备不想被过滤时，在「基础设置 → 插件设置」填写：

- **不参与接管的接口**：网络设备名，例如 `br-guest wg0`；
- **不参与接管的客户端 IP / CIDR**：例如 `192.168.1.50 192.168.2.0/24 fd00::5`。

命中的查询由 nft 规则直接交给系统 DNSMasq（1745）应答，不进入 AdGuard Home，也不计入统计；指向 `8.8.8.8` 这类外部 DNS 的查询直接放行。留空表示全部接管。

AdGuard Home 官方配置没有「按接口放行」的开关（`allowed_clients` 是只接受、`disallowed_clients` 是丢弃），所以插件在防火墙层实现，不改 YAML，也不影响 `--check-config`。

排查：

```sh
nft list chain inet fw4 agh_dns_redirect
```

能看到 `AGH bypass ... to-dnsmasq` 与对应 `direct` 规则即已生效。

---

## 5. 自定义域名转发（`server=/域名/IP`）

DNSMasq 中已有的 `server=/corp.example/10.0.0.1` 会被保留，不同方式表现不同：

- **接管 53**：查询先到 AdGuard Home，过滤和统计照常；自定义规则只影响 AdGuard Home 上游的解析路径，不绕过过滤；
- **DNSMasq 上游**：DNSMasq 优先匹配域名规则，这些域名直接发给指定服务器，不经过 AdGuard Home，也不计入统计。

需要这些域名也走过滤时，把规则改到 AdGuard Home 的上游，用 `[/corp.example/]10.0.0.1` 的写法配置。

---

## 6. Clash 前置说明

部分 Clash 配置会把 53 查询直接劫持到 7874。如果不想让 AdGuard Home 占 53，可选「Clash 前置」，插件会自动：

- 让 AdGuard Home 监听 `5335`，上游改为真实 DNS（WAN 优先，其次公共 DNS），绝不指向 Clash；
- 开启 Clash 自定义 DNS（`enable_custom_dns=1`），新增 `127.0.0.1:5335` 的 nameserver，暂时禁用其它 nameserver，并关闭「追加 WAN DNS」（`append_wan_dns=0`）；
- 原值全部记录在插件 UCI 中，停止或切换方式时恢复，并重启 Clash 使配置生效；
- 要求 Clash 内核正在运行且 DNS 劫持已开启，否则面板会提示「被绕过」。

限制：

- 来源都是 Clash（`127.0.0.1`），没有逐设备统计；
- Clash 的 fake-IP 会对所有 A 记录返回 `198.18.x.x`，被拦截的域名在 DNS 层不会显示成 `0.0.0.0`，实际拦截发生在连接阶段；
- 加密上游只在这个模式生效，因为此时 AdGuard Home 才直接查询真实上游。

---

## 7. 「Clash 串联」为什么下线

该模式曾把 `server=/#/127.0.0.1#5333` 写进 DNSMasq 的 `conf-dir`，让查询先过 AdGuard Home 再交给 Clash。实际环境中：

- Clash 会把 `server=127.0.0.1#7874` 写进 `dhcp.@dnsmasq[0].server`，生成的配置里它排在 `conf-dir` 之前；
- 加 `strict-order` 后 DNSMasq 按顺序先问 Clash，Clash 有应答就不会再问 AdGuard Home；
- Clash 每次启动还会重写这条上游，转发文件随时失效。

结果就是「显示已接管、实际没过滤」。该选项已移除，旧配置在保存或启动时自动迁移为「接管 53 端口」。

---

## 8. 启动顺序

开机顺序固定为 **DNSMasq（19）→ AdGuard Home（95）→ Clash / PassWall / OpenBox（99）**：

- 接管 53 时，AdGuard Home 依赖先启动的 DNSMasq（1745）；
- Clash 前置时，Clash 的上游写着 `127.0.0.1:5335`，必须等 AdGuard Home 先监听；
- PassWall 前置下，PassWall 启动后才会开始分流，上游按默认端口 `11400` 预写，不阻塞上网。

插件已注册 `START=95`、`STOP=01`，无需手动调整。

| 方式 | 顺序要求 | 说明 |
|---|---|---|
| Clash 前置 | 无 | AdGuard Home 上游是真实 DNS，不依赖 Clash |
| 接管 53 端口 | 可与 Clash 劫持同用 | 自定义链先收回 53，再经 DNSMasq（1745）；开启 Clash「DNS 转发」时交给 7874，否则走 WAN DNS |
| PassWall 前置 | PassWall 启动后分流 | 收回链先占 53，上游指向 PassWall DNS；未启动时回退 1745 |
| DNSMasq 上游 / 仅面板 | 无 | 不涉及 53 端口劫持 |

Clash 重启期间 DNS 会短暂中断 1～2 秒，属正常现象。

---

## 9. 切换与停止

- 切换方式：先把 DNSMasq 恢复为接管前的端口、`noresolv`、`resolvfile`、`server`，再按新方式配置；
- 停止服务或卸载：执行同样的恢复逻辑，不写入公共 DNS；
- 「接管 53」「PassWall 前置」创建的 nft 链会在停止时删除，避免残留规则影响系统 DNS；
- 插件补的 DHCP `option 6` 会按记录逐段移除，用户手动配置的条目保留；
- KuWrt / iStoreOS 的 `dns_redirect` 若由插件关闭过，会在停止、切换或卸载时恢复原值；
- 切换后建议在概览点「开始检测」，确认内核、进程、端口与 53 链路正常。

相关检查命令见 [[排障手册]]。

---

## 10. OpenBox 协同（接管 53 自动识别）

OpenBox（OpenWrt 代理插件）使用「DNSMasq 转发」接管 DNS 时，插件保持「接管 53 端口」即可，**不需要新增或切换接管方式**，也不会修改 OpenBox 自身文件：

```text
客户端 → 53 AdGuard Home（过滤、逐设备统计）
      → 1745 DNSMasq → 7853 OpenBox（FakeIP、按域名 / 全量分流）→ 代理上游
```

- OpenBox 写入 DNSMasq 配置目录的 `open-box.conf`（`server=/域名/127.0.0.1#7853`）由 OpenBox 管理；插件只在文件缺失 / 被改坏时从 OpenBox 源文件补回；
- OpenBox 管理 DNSMasq 上游（`server` / `noresolv` / `resolvfile`）期间，插件快照只备份端口，停止、重启或切换接管方式都不会覆盖 OpenBox 或用户设置的上游；
- 从「DNSMasq 上游」等模式切回接管 53 时，会自动清理指向失效本机端口（如 `/#/127.0.0.1#5333`）或旧 Clash 端口（`127.0.0.1#7874`）的默认上游；若 `noresolv=1` 且没有可用默认上游，则恢复原有上游；
- 若 OpenBox 的 DNS 接管方式为劫持 / TUN / 重定向类，会与「接管 53」冲突，概览页会给出提示，请把 OpenBox 改回「DNSMasq 转发」；
- OpenBox 内核未运行或 7853 未监听时，概览页提示 OpenBox 未就绪；开机后 OpenBox 比 AdGuard Home 晚数十秒就绪，期间其托管域名可能短暂解析失败，属正常现象；
- 自检与排查可看 `uci get dhcp.@dnsmasq[0].port`（应为 1745）、`uci get dhcp.@dnsmasq[0].server`（应不含失效本机端口）、`ls /tmp/dnsmasq.*.d/open-box.conf`；概览「DNS 链路」正常时显示 `OpenBox 7853` 节点。
