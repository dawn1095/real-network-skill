# 代理策略 [Proxy]

`[Proxy]` 段声明可用的代理节点（也被称作策略出站）。每条规则命中后指向一个策略。

## 内置策略

| 策略 | 作用 |
|------|------|
| `DIRECT` | 直连（不代理） |
| `REJECT` | 拒绝连接（主动拒绝） |
| `REJECT-DROP` | 丢弃（客户端超时） |
| `REJECT-TINYGIF` | 返回 1px GIF 图片（常用于广告） |
| `REJECT-NO-DROP` | 返回错误 |
| `CELLULAR` | 仅蜂窝网络（iOS） |
| `HYBRID` | 混合当前网络（Mac） |
| `NO-HYBRID` | 禁止混合 |

```ini
[Proxy]
Proxy = trojan, example.com, 443, password=..
DIRECT = direct
REJECT = reject
```

## 支持的代理协议

| 协议 | 配置关键字 | 说明 |
|------|-----------|------|
| HTTP 代理 | `http` | 明文字面 HTTP |
| HTTPS 代理 | `https` | TLS 包裹的 HTTP 代理 |
| SOCKS5 | `socks5` | 标准 SOCKS5（支持 UDP） |
| SOCKS5-TLS | `socks5-tls` | 带 TLS 的 SOCKS5 |
| Shadowsocks | `ss` | AEAD/经典加密（aes-128-gcm、chacha20-poly1305 等） |
| VMess | `vmess` | V2Ray VMess（vmess id / uuid、tls、ws、http2） |
| Trojan | `trojan` | TLS + Trojan |
| VLESS | `vless` | V2Ray VLESS |
| TUIC | `tuic` | 基于 QUIC 的 TUIC v5 |
| Hysteria 2 | `hysteria2` | QUIC 代理 |
| Snell | `snell` | Surge 自研协议（Surge 可用） |
| WireGuard | `wireguard` | 见 wireguard 文档（专用 Section） |
| SSH | `ssh` | SSH 隧道（见 ssh 文档） |
| AnyTLS / Shadow-TLS | 相应关键字 | 混淆类协议 |

各协议通用/特有参数（用 `,` 分隔的 键=值）：`password`、`encrypt-method`、`username`、`tls`、`sni`、`ws`、`ws-opts`、`http2`、`obfs`、`underlying-node`、`udp-relay`、`port-hop` 等。

## 代理链（underlying-node）

一个节点可以基于另一个节点实现代理链：

```ini
[Proxy]
Base = ss, server-a, 8388, encrypt-method=aes-128-gcm, password=..
Upper = ss, server-b, 8388, encrypt-method=chacha20-poly1305, password=.., underlying-node=Base
```

## 外部节点订阅（proxy-provider）

```ini
[Proxy]
Sub-001 = proxy, https://airport.example.com/subscribe, interval=86400, filter=.*
```

- 通过 `proxy` 关键字 + URL 拉取远程节点列表。
- `interval`：更新间隔（秒）。
- `filter`：正则过滤进入的节点。
- 订阅到的节点可被策略组按 `filter` 引用（见 policy-group.md）。

## 节点参数与调优键

在 `[General]` 或节点上可配置：

- `test-url` / `test-timeout`：测速 URL 与超时。
- `tfo`（TCP Fast Open）、`ecn`、`mptcp`：网络优化开关。
- `block-quic`：强制禁用 QUIC。
- `udp-relay`：是否为 UDP 中继。
- `sni`：TLS SNI 覆盖，常用 `sni=cloudflare.com`。

## 快速排查

1. **协议不匹配**：节点类型关键字错误或拼错会导致连接失败。
2. **密码/加密方式**：需与服务器端完全一致。
3. **TLS 校验**：自签证书需配置相应 SNI 或关闭校验（谨慎）。
4. **UDP**：部分协议默认不中继 UDP，游戏/语音需显式开启。
5. **测速失败**：检查 `proxy-test-url` 与订阅是否过期。

## 相关文件

- 策略组：`policy-group.md`
- 代理链/更多协议细节、WireGuard/SSH：参考对应手册章
- DNS 与节点：`dns.md`

## 参考来源

- https://manual.nssurge.com/proxy/...（协议与参数）
- https://surge.mitsea.com/policy（内置策略与写法）