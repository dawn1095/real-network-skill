# DNS

Surge 的 DNS 处理与规则/策略深度关联。理解"哪些情况会触发本地 DNS 解析"是配置正确的关键。

## 何时触发 DNS

- **域名类规则**（DOMAIN / DOMAIN-SUFFIX / DOMAIN-KEYWORD / DOMAIN-SET / RULE-SET 含域名）→ **不触发**本地 DNS。
- **IP 类规则**（GEOIP / IP-CIDR / IP-ASN）、**FINAL**、**DIRECT 策略** → **触发**本地 DNS 解析。
- 因此要按域名分流又避免解析，使用域名规则并在 IP 规则上加 `no-resolve`。

## 配置 DNS 服务器

`[General]` 中配置：

```
dns-server = 223.5.5.5, 8.8.8.8
encrypted-dns-server = https://dns.alidns.com/dns-query
```

- `dns-server`：明文字面 DNS（逗号分隔多个）。
- `encrypted-dns-server`：DoH（`https://`）或 DoQ（`quic://`）。
- 可用 `external` 让 Surge 将查询交由系统解析。

## DoH / DoQ / 加密 DNS

- DoH：`encrypted-dns-server = https://dns.cloudflare.com/dns-query`
- DoQ：`encrypted-dns-server = quic://dns.adguard-dns.com`
- 加密 DNS 用于防污染、防劫持。

## [Host] 本地 DNS 映射

`[Host]` 提供本地固定的解析结果，优先级高于远端 DNS：

```
[Host]
*.example.com = 127.0.0.1
myapp.com = server:system
alias.example = server:syslib
```

- 值可为 IP 地址、`server:system`（用系统解析）、`server:syslib`、或一个映射别名。
- 支持通配符、别名、自定义 DNS 服务器三种功能。

## Fake IP 与增强模式

- 开启增强模式后，Surge 对通过域名匹配走代理的域名返回**虚假 IP（Fake IP）**，如 `198.18.0.2`。
- 域名被直接匹配（域名规则）时使用 Fake IP 可避免真实 DNS 查询造成泄漏。
- `fake-ip-filter` 列出不走 fake-ip 的域名（如需要真实 IP 的本地服务）。

```
enhanced-mode = fake-ip
fake-ip-filter = *.local, 127.0.0.1
```

## DNS 与分流的最佳实践

1. 用**域名规则 + 远端/加密 DNS**，把解析与分发尽量放在代理端，减少本地泄漏。
2. 避免不必要的 IP 类规则触发本地解析；确需用 IP 规则时加 `no-resolve`。
3. 中国大陆访问场景常用 `dns-server = 223.5.5.5` + `fake-ip` + 域名规则。
4. 参考 Sukka 的 DNS 防泄漏方案：非直连域名一定走 Fake IP + 域名匹配。

## 相关文件

- 增强模式（Fake IP 原理）：`others.md`
- 规则与 DNS 交互：`rules.md`

## 参考来源

- https://manual.nssurge.com/dns/...（覆盖、DoH/DoQ、本地映射）
- https://kb.nssurge.com/.../dns（DNS 深挖）