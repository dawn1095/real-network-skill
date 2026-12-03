# DNS

`dns` 为顶层键。支持 UDP、DoT、DoH、DoQ、DoH3，通过 Forward 规则把不同域名分发到不同上游组。存在两条解析路径：

- **默认 DNS**：处理用户流量，按 Forward 规则匹配上游，未命中回退 Bootstrap；连接上游时遵循代理规则。
- **代理 DNS**：解析代理服务器自身域名时使用，连接上游强制直连（避免 DNS → 代理 → DNS 循环依赖）。配置 `proxy_nameservers` 后强制走该列表（**绕过 Forward**）；未配置时与默认 DNS 共用 Forward。

## 解析流程

1. **Hosts**：命中本地映射直接返回 IP，或把映射域名作为别名继续解析。
2. **Forward**：按顺序匹配，首条命中决定上游；SSID/BSSID/Cellular 规则依赖当前网络，网络变化清空匹配缓存。
3. **默认上游**：全部未命中 → 默认 DNS 回退 Bootstrap。
4. **Block IPs**：响应中命中 `block_ips` 的记录被过滤；全部被过滤视为解析失败。

## bootstrap（启动 DNS）

启动阶段与最终回退用的 DNS，仅传统 UDP（端口 53），不遵循代理规则（直连）。用途：解析加密上游主机名 + 最终兜底。支持 `IP` / `IP:port` / 特殊值 `system`（合并系统 DNS）。

```yaml
dns:
  bootstrap:
    - system
    - 223.5.5.5
```

## upstreams（DNS 服务器组）

为上游分组命名，组内多服务器并发竞速：

| 格式 | 协议 |
|------|------|
| `1.1.1.1` / `udp://1.1.1.1` | 传统 UDP（53） |
| `tls://1.1.1.1` | DoT（853） |
| `https://8.8.8.8/dns-query` | DoH（443） |
| `quic://dns.adguard-dns.com` | DoQ（853） |
| `h3://dns.example.com/dns-query` | DoH3（443） |
| `bootstrap` / `system` | 展开为对应组的全部服务器 |

```yaml
dns:
  upstreams:
    google:
      - https://8.8.8.8/dns-query
      - https://8.8.4.4/dns-query
```

## forward（转发规则）

按顺序匹配域名，首条命中把查询发给 `value`。`value` 可为：`upstreams` 组名、单个服务器地址（隐式临时组）、`bootstrap`、`system`、`reject`（拒绝解析）。

匹配类型：`domain`、`domain_keyword`、`domain_suffix`（按 `.` 边界）、`domain_wildcard`（glob，示例页亦用 `wildcard`）、`domain_regex`（PCRE2，示例页亦用 `regex`）、`proxy_rule_set`（预编译远程规则集，含 `update_interval`）、`ssid`、`bssid`、`cellular`。

```yaml
dns:
  forward:
    - domain_suffix:
        match: "cn"
        value: bootstrap
    - proxy_rule_set:
        match: "https://example.com/china-domains.list"
        value: bootstrap
        update_interval: 86400
    - domain_regex:
        match: "^ad\\..*|^ads\\..*"
        value: reject
    - domain_wildcard:
        match: "*"
        value: google
```

## hosts（主机映射）

glob 模式把主机名映射到一个或多个 IP/域名，首条命中返回；映射目标含域名时作为别名继续按 Forward 解析：

```yaml
dns:
  hosts:
    "*.google.com": 142.250.80.46
    "example.com": www.example.com
    "cdn.example.com":
      - 1.2.3.4
      - 5.6.7.8
```

## 其他字段

| 字段 | 说明 |
|------|------|
| `proxy_nameservers` | 代理 DNS 强制上游列表（配置后跳过 Forward，全部直连） |
| `block_ips` | 过滤 DNS 响应中的 IP/CIDR（防污染）；仅全部记录被过滤才算失败 |
| `skip_tls_verify` | 对加密 DNS 上游跳过 TLS 校验（仅自签证书场景） |
| `public_ip_lookup_url` | 返回纯文本 IP 的 URL；结果作为 EDNS Client Subnet 附加到上游查询，优化 CDN 调度 |

```yaml
dns:
  proxy_nameservers:
    - tls://dns.google
  block_ips:
    - 0.0.0.0
    - 127.0.0.1
  skip_tls_verify: false
  public_ip_lookup_url: https://ifconfig.me/ip
```

## 常见问题

- **为什么需要 Bootstrap**：加密上游（`tls://dns.google` 等）的域名要先解析，必须用 IP 直连的 UDP DNS。
- **Forward 未命中走哪**：默认 DNS 走 Bootstrap；代理 DNS 未配置 `proxy_nameservers` 时走 Forward（未命中回退 Bootstrap），配置后完全不进 Forward。
- **代理 DNS 为何直连**：避免"解析代理域名 → 走代理 → 又要解析"的循环依赖。

## 参考来源

- https://egernapp.com/zh-CN/docs/configuration/dns
