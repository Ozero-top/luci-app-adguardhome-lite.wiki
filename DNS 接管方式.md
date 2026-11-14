# DNS 接管方式

插件提供四种接管方式，在「基础设置 → 插件配置 → DNS 接管方式」切换。切换时会先恢复接管前的 DNSMasq 设置，再按新方式配置，不会叠加。

## 1. 四种方式

| 方式 | 完整链路 | 适用场景 |
|---|---|---|
| **接管 53 端口**（默认） | 客户端 → 53 AdGuard Home → 1745 DNSMasq → 7874 Clash DNS / 上游 DNS | 想逐设备统计；装了 Clash、开着 DNS 劫持 / 转发也能用 |
| DNSMasq 上游 | 客户端 → 53 DNSMasq → 5333 AdGuard Home → 自动上游 | 不想让 AdGuard Home 占 53，且没有程序抢 53 |
| Clash 前置 | 客户端 → Clash 劫持 → 7874 Clash DNS → 5335 AdGuard Home → 真实 DNS | 不想让 AdGuard Home 占 53，不需要逐设备统计 |
| 仅面板模式 | 不接管 DNS，仅提供管理面板 | 先体验面板，或手动接管 |

### 怎么选

| 目标 | 推荐 |
|---|---|
| 逐设备统计、所有域名先过滤，同时保留 fake-IP 与分流 | 接管 53 + Clash DNS 劫持 / 转发 |
| 不使用 Clash | 接管 53 |
| 不想让 AdGuard Home 占 53，也不在乎逐设备统计 | Clash 前置 |

> 不要同时让一方的上游指向另一方：Clash 前置的上游必须是真实 DNS，否则会形成查询环。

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

插件会写入独立的 `agh_dns_redirect` 链（`priority -101`），排在 Clash 规则之前，把局域网设备的 53 查询（IPv4 + IPv6）收回路由器 53 端口。所以 Clash 的劫持目标写 `:53`、`:1745` 还是 `:7874`，都不会跳过 AdGuard Home。写入后会实际校验规则是否存在，缺失时自动重载防火墙。

过滤、逐设备统计、fake-IP 与分流可以同时保留。Clash 必须保持运行（DNSMasq 上游指向 7874），停止时会解析失败。

### 检查

```sh
nft list chain inet fw4 agh_dns_redirect
nft list chain inet fw4 dstnat | grep 'Clash DNS Hijack'
```

- 有 `agh_dns_redirect` 链且含 `redirect to :53`：正常；
- 没有该链且 Clash 劫持直接指向 `:7874`：查询会跳过 AdGuard Home，重新保存一次「接管 53 端口」；
- 面板提示「被 Clash 绕过」时同样按上面的方式处理，或改用 Clash 前置。

---

## 3. 排除接口与客户端（仅接管 53）

访客网络、IoT 网段或某台自建 DNS 的设备不想被过滤时，在「基础设置 → 插件配置」填写：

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

## 4. 自定义域名转发（`server=/域名/IP`）

DNSMasq 中已有的 `server=/corp.example/10.0.0.1` 会被保留，不同方式表现不同：

- **接管 53**：查询先到 AdGuard Home，过滤和统计照常；自定义规则只影响 AdGuard Home 上游的解析路径，不绕过过滤；
- **DNSMasq 上游**：DNSMasq 优先匹配域名规则，这些域名直接发给指定服务器，不经过 AdGuard Home，也不计入统计。

需要这些域名也走过滤时，把规则改到 AdGuard Home 的上游，用 `[/corp.example/]10.0.0.1` 的写法配置。

---

## 5. Clash 前置说明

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

## 6. 「Clash 串联」为什么下线

该模式曾把 `server=/#/127.0.0.1#5333` 写进 DNSMasq 的 `conf-dir`，让查询先过 AdGuard Home 再交给 Clash。实际环境中：

- Clash 会把 `server=127.0.0.1#7874` 写进 `dhcp.@dnsmasq[0].server`，生成的配置里它排在 `conf-dir` 之前；
- 加 `strict-order` 后 DNSMasq 按顺序先问 Clash，Clash 有应答就不会再问 AdGuard Home；
- Clash 每次启动还会重写这条上游，转发文件随时失效。

结果就是「显示已接管、实际没过滤」。该选项已移除，旧配置在保存或启动时自动迁移为「接管 53 端口」。

---

## 7. 启动顺序

开机顺序固定为 **DNSMasq（19）→ AdGuard Home（95）→ Clash（99）**：

- 接管 53 时，AdGuard Home 依赖先启动的 DNSMasq（1745）；
- Clash 前置时，Clash 的上游写着 `127.0.0.1:5335`，必须等 AdGuard Home 先监听。

插件已注册 `START=95`、`STOP=01`，无需手动调整。

| 方式 | 顺序要求 | 说明 |
|---|---|---|
| Clash 前置 | 无 | AdGuard Home 上游是真实 DNS，不依赖 Clash |
| 接管 53 端口 | 可与 Clash 劫持同用 | 自定义链先收回 53，再经 DNSMasq（1745）交给 Clash（7874） |
| DNSMasq 上游 / 仅面板 | 无 | 不涉及 53 端口劫持 |

Clash 重启期间 DNS 会短暂中断 1～2 秒，属正常现象。

---

## 8. 切换与停止

- 切换方式：先把 DNSMasq 恢复为接管前的端口、`noresolv`、`resolvfile`、`server`，再按新方式配置；
- 停止服务或卸载：执行同样的恢复逻辑，不写入公共 DNS；
- 「接管 53」创建的 nft 链会在停止时删除，避免残留规则影响系统 DNS。

相关检查命令见 [[排障手册]]。
