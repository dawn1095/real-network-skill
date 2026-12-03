# 通用参数与隐式参数

官方文档：https://lowertop.github.io/Shadowrocket/#通用参数

## 通用参数（UI 可编辑）

位于 `[General]` 字段，格式：`key = value`

### skip-proxy（跳过代理）
跳过代理接口，使用 TUN 接口接管。强制列表中的域名/IP 交由 TUN 接口处理，用于提高应用兼容性。开启 TUN 模式时可忽略此列表。

### tun-excluded-routes（TUN旁路路由）
TUN 接口只能处理 TCP 协议，使用此选项绕过指定 IP 范围，让其他协议通过。

### dns-server（DNS覆写）
使用普通 DNS 或加密 DNS 覆盖默认系统 DNS。仅针对直连类域名解析，并行查询，使用最快返回结果。

支持格式：
```
dns-server = 223.5.5.5,119.29.29.29           # 普通 DNS
dns-server = https://dns.alidns.com/dns-query   # DoH
dns-server = h3://dns.alidns.com/dns-query      # DoH3
dns-server = quic://223.5.5.5                   # DoQ
dns-server = tls://223.5.5.5                    # DoT
```

DoH 链接后加 `#no-h3` 关闭 HTTP/3 尝试。

### fallback-dns-server（备用DNS）
DNS 查询失败或超过 2 秒时回退备用 DNS。`system` 或留空表示回退系统 DNS。

### ipv6（启用IPv6支持）
`true` 启用，`false` 不启用。即使不启用，节点域名支持 IPv6 时也会使用 IPv6 地址访问。

### prefer-ipv6（首选IPv6）
优先查询 AAAA 记录并优先使用 IPv6 结果。

### private-ip-answer（私有IP应答）
不启用时，域名解析返回私有 IP 会被认为劫持而强制代理。

### tun-included-routes（TUN包含路由）
添加较小的路由表，确保流量通过 Shadowrocket 接口。

### always-real-ip（总是真实IP）
TUN 处理 DNS 请求时返回真实 IP 而非 Fake-IP。

### hijack-dns（DNS劫持）
劫持硬编码 DNS 服务器的查询，如 Netflix 使用的 Google DNS。

### include（包含配置）
当前配置包含另一个配置，优先级更高。

---

## 隐式参数（仅纯文本编辑）

⚠️ 仅支持在 `[General]` 字段纯文本设置，无 UI 界面

### dns-direct-system
直连域名类规则使用系统 DNS 查询。`true` 启用。

### icmp-auto-reply
ping 数据包自动回复。`true` 启用。

### always-reject-url-rewrite
重写 REJECT 策略在所有全局路由模式下生效。`true` 启用。

### dns-direct-fallback-proxy
直连域名解析失败后使用代理。`true` 启用。

### udp-policy-not-supported-behaviour
UDP 匹配到不支持 UDP 的节点时的回退行为：`DIRECT` 或 `REJECT`。

### stun-response-ip
返回虚假 IP 防止 WebRTC 泄露：
```
stun-response-ip=1.1.1.1
stun-response-ipv6=::1
```

### compatibility-mode（网络兼容模式）
```
compatibility-mode = 0  # 自动/禁用
compatibility-mode = 1  # Proxy with Loopback Address
compatibility-mode = 2  # Proxy Only
compatibility-mode = 3  # TUN Only
compatibility-mode = 4  # Proxy without Loopback Address
compatibility-mode = 5  # No Default Route
```

### always-ip-address
强制所有域名使用本地 DNS 解析。`true` 启用。

### proxy-dns-server
使用指定 DNS 解析所有节点域名。

### close-if-proxy-chain-missing
代理链丢失时关闭连接。`true` 时 Reject，`false` 时跳过中转直连。

### ipv6-only-if-no-ipv4-dns
仅获取到 IPv6 DNS 时认为是 IPv6 Only 网络。`true` 启用。

### block-quic（QUIC屏蔽策略）
```
block-quic = all-proxy   # 仅代理连接屏蔽 QUIC
block-quic = all         # 所有连接屏蔽 QUIC
block-quic = always-allow  # 始终允许 QUIC
```

### use-local-host-item-for-proxy
本地 HOST 映射对代理生效。`true` 时代理连接使用映射地址。

### allow-dns-svcb
允许 DNS SVCB 查询。默认 `false` 禁止。

### allow-dns-all
允许所有 DNS 查询类型正常转发。默认 `true`。
