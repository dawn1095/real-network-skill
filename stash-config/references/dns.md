# DNS 配置详解

## 基本结构

```yaml
dns:
  # 用于解析 DNS 服务器域名的初始 DNS
  default-nameserver:
    - 223.5.5.5
    - 114.114.114.114
    - system          # 使用 iOS 系统 DNS

  # 主要 DNS 服务器（建议不超过 2 个）
  nameserver:
    - https://doh.pub/dns-query
    - https://dns.alidns.com/dns-query
    - quic://dns.adguard.com:853
    - doq://test.dns.nextdns.io:853
    - system

  # 跳过证书验证
  skip-cert-verify: true

  # 特定域名使用特定 DNS
  nameserver-policy:
    'www.baidu.com': 114.114.114.114
    '+.internal.crop.com': system
    '*.example.com':
      - https://dns.alidns.com/dns-query
      - https://doh.pub/dns-query
    'geosite:cn':
      - 223.5.5.5
      - 119.29.29.29

  # Fake IP 过滤（这些域名返回真实 IP）
  fake-ip-filter:
    - '+.stun.*.*'
    - '+.stun.*.*.*'
    - '+.stun.*.*.*.*'
    - '+.stun.*.*.*.*.*'
    - 'lens.l.google.com'           # Google Voices
    - '*.n.n.srv.nintendo.net'      # Nintendo Switch
    - '+.stun.playstation.net'       # PlayStation
    - 'xbox.*.*.microsoft.com'       # XBox
    - '*.*.xboxlive.com'
    - '*.msftncsi.com'              # Microsoft
    - '*.msftconnecttest.com'
```

## DNS 协议类型

| 协议 | 格式 | 端口 |
|------|------|------|
| UDP | `223.5.5.5` | 53 |
| TCP | `tcp://223.5.5.5` | 53 |
| DoT | `tls://dns.alidns.com` | 853 |
| DoH | `https://doh.pub/dns-query` | 443 |
| DoQ | `quic://dns.adguard.com:853` | 853 |

## nameserver-policy 高级用法

```yaml
nameserver-policy:
  # 单个域名
  'www.baidu.com': 114.114.114.114

  # 通配符域名
  '*.example.com':
    - https://dns.alidns.com/dns-query
    - https://doh.pub/dns-query

  # 多级通配符
  '+.internal.crop.com': system

  # 使用 geosite 预定义集合
  'geosite:cn':
    - 223.5.5.5
    - 119.29.29.29

  # 多个 DNS 服务器（Stash 使用最先获得的解析记录）
  '*.example.com':
    - https://dns.alidns.com/dns-query
    - https://doh.pub/dns-query
```

## Fake IP 模式

Stash 默认使用 Fake IP 模式解析域名，返回虚拟 IP 以加速连接。

**fake-ip-filter** 中的域名将返回真实 IP：
- STUN 相关域名（NAT 穿透）
- 游戏主机服务（Nintendo、PlayStation、Xbox）
- Microsoft 网络检测域名
- Google Voices

## 最佳实践

1. **default-nameserver**：使用国内公共 DNS（如 223.5.5.5）
2. **nameserver**：不超过 2 个，避免增加系统功耗
3. **nameserver-policy**：为国内域名指定国内 DNS
4. **skip-cert-verify**：解决部分 DoH/DoT 兼容性问题
5. **fake-ip-filter**：排除需要真实 IP 的服务
