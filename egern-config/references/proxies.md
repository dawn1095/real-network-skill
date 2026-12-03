# 代理节点 proxies

`proxies` 定义实际出站的代理节点。**每项以协议名作为 YAML 键**（不是 `type:` 字段）：

```yaml
proxies:
  - shadowsocks:
      name: MyProxy
      server: 127.0.0.1
      port: 443
      method: chacha20-ietf-poly1305
      password: Password
```

## 支持的协议（14 种）

`shadowsocks`、`snell`、`trojan`、`anytls`、`hysteria2`、`tuic`、`socks5`、`socks5_tls`、`ssh`、`http`、`https`、`vmess`、`vless`、`wireguard`。

所有 `bool` 类型字段默认 `false`。`name` 均为必填且全局唯一；`server`（IP 或域名）与 `port` 均为必填。

## 跨协议通用可选字段

| 字段 | 说明 |
|------|------|
| `tfo` | TCP Fast Open |
| `udp_relay` | UDP 转发（不支持 UDP 的协议除外，如 SSH） |
| `sni` | TLS SNI，默认取 `server` 值（仅 TLS 类协议） |
| `skip_tls_verify` | 跳过 TLS 证书校验（TLS 类协议） |
| `fingerprint_sha256` | 服务端叶子证书 SHA-256 指纹（hex，可用 `:`/`-` 分隔）；配置后固定校验叶子证书 DER 摘要、跳过 CA 链验证；与 `skip_tls_verify` 互斥 |
| `reality` | REALITY 配置（与普通 TLS 互斥）：`public_key`（必填，Base64 URL-safe）+ `short_id`（可选，hex）；配置后 `skip_tls_verify`/`fingerprint_sha256` 被忽略 |
| `shadow_tls` | ShadowTLS 传输层：`password`（必填）+ `sni`（伪装域名）。适用于 SS/Trojan/AnyTLS/SOCKS5/SOCKS5_TLS/SSH/HTTP/HTTPS/Vmess/Vless |
| `block_quic` | 阻止 QUIC，节点级优先级最高 |
| `prev_hop` | 前置代理名称，构建代理链：本机 → 前置代理 → 当前代理 → 目标 |
| `ip_version` | `server` 为域名时的解析策略：`dual_stack`（默认）/`v4_only`/`v6_only`/`v4_prefer`/`v6_prefer` |

### block_quic 协议默认值

- 默认**阻止**（`true`）：`trojan`、`anytls`、`vmess`、`vless`、`ssh`（SSH 无法转发 UDP）。
- 默认**放行**（`false`）：`shadowsocks`、`snell`、`hysteria2`、`tuic`、`socks5`、`socks5_tls`、`wireguard`。
- 三层优先级：节点 > 策略组 > 全局。

## 各协议关键字段

### shadowsocks

- `method`（必填）：AEAD-2022（`2022-blake3-aes-128-gcm` 等）/ AEAD（`chacha20-poly1305`、`aes-256-gcm`、`aes-128-gcm`）/ Stream（大量旧算法）。2022 协议密码为 Base64 密钥。
- `udp_port`：TCP/UDP 分端口监听时的 UDP 专用端口。
- `obfs` / `obfs_host` / `obfs_uri`：混淆（`http`/`tls`）。
- `password`、`tfo`、`udp_relay` 等。

### snell

- `psk`（必填）、`version`（`1`~`5`，默认 1，v5 按 v4 实现）、`reuse`（仅 v4）、`udp_relay`（仅 v3/v4）、`obfs`/`obfs_host`（默认 `bing.com`）。

### trojan

- `password`（必填）、`websocket`（`path` 必填 + `host`）、`skip_tls_verify`、`fingerprint_sha256`、`reality`、`shadow_tls`。

### anytls

- `password`（必填）。**注意**：`skip_tls_verify` 未配置时默认跳过校验（惯用自签证书，认证由密码完成）；显式 `false` 开启 CA 链校验。支持 `reality`、`shadow_tls`。

### hysteria2

- `auth`（必填）、`obfs`（`salamander`）+ `obfs_password`、`skip_tls_verify`、`fingerprint_sha256`。
- `port_hopping`：端口跳跃，`"8080"` / `"20000-30000"` / `"1234,5000-6000,8080"`；`port_hopping_interval`（秒）。
- `bandwidth`：上行带宽 Mbps，配置后启用 Brutal 拥塞控制，建议设实际带宽的 80%-90%。

### tuic

- `uuid` + `password`（均必填）、`udp_relay_mode`（`native` 默认 / `quic`）、`alpn`（如 `[h3]`）、`port_hopping` / `port_hopping_interval`、`fingerprint_sha256`。

### socks5 / socks5_tls

- `username` / `password`（可选）。`socks5_tls` = SOCKS5 + TLS，多 `sni`、`skip_tls_verify`、`fingerprint_sha256`、`reality`。

### ssh

- `username`（必填）；`password` 与 `private_key`（内联 PEM/OpenSSH 私钥内容，非路径）二选一或同用（私钥优先）。
- `host_keys`：known_hosts 格式公钥行列表，配置后固定校验服务端 host key。
- 仅转发 TCP（`direct-tcpip`，类似 `ssh -L`），**不转发 UDP**。

### http / https

- `username` / `password`（可选）、`headers`（自定义请求头）。`https` 另有 TLS 字段（`sni` 等）。

### vmess / vless

- `user_id`（必填 UUID）。vmess 另需 `security`（必填：`auto`/`aes-128-gcm`/`chacha20-poly1305`/`none`/`zero`）与可选 `legacy`。
- vless 支持 `flow`（`xtls-rprx-vision`）。
- `transport`：传输配置，见下节。

### wireguard

- `private_key` + `peer_public_key`（必填，Base64 X25519 32 字节）。
- `preshared_key`、`reserved`（3 字节数组，WARP 客户端标识）、`local_ipv4` / `local_ipv6`（CIDR 或纯 IP，至少其一）、`dns_servers`、`mtu`、`keepalive`（秒）。

## Vmess Transport（vmess/vless 的 transport 字段）

| 类型 | 键 | 要点 |
|------|-----|------|
| HTTP/1.1 伪装 | `http1` | `method`/`path`/`headers` |
| HTTP/2 | `http2` | 同上 + TLS 字段（`sni`/`skip_tls_verify`/`fingerprint_sha256`） |
| TLS | `tls` | `sni` 等，支持 `reality` |
| WebSocket+TLS | `wss` | `path`/`headers`/TLS 字段 |
| WebSocket 明文 | `ws` | `path`/`headers` |
| gRPC | `grpc` | `service_name`（`/` 开头切换自定义路径模式）、`user_agent`（默认伪装 Chrome）、ALPN `h2` 始终加密；支持 `reality` |

```yaml
- vless:
    name: MyVless
    server: 127.0.0.1
    port: 443
    user_id: 27848739-7e62-4138-9fd3-098a63964b6b
    udp_relay: true
    transport:
      wss:
        path: "/ws"
        sni: www.bing.com
```

## 参考来源

- https://egernapp.com/zh-CN/docs/configuration/proxies
