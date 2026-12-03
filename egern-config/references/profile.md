# 配置总览 / Profile.yaml

Egern 的所有配置都位于 **`Profile.yaml`**（YAML 格式，缩进敏感），可在 App 内新建、编辑、从 iCloud/文件导入，或从 URL 订阅托管配置。

**重要**：所有配置键（`dns`、`proxies`、`policy_groups`、`rules`、`url_rewrites` 等）均为**顶层键**，不包裹在 `general:` 之下。

## 官方文档

- 中文：https://egernapp.com/zh-CN/docs/intro/ （入口）
- 配置示例（完整参考）：https://egernapp.com/zh-CN/docs/configuration/example
- 英文版：https://egernapp.com/docs/intro/

## 顶层键完整清单

### 全局/网络参数（标量与列表）

| 键 | 默认值 | 说明 |
|----|--------|------|
| `auto_update` | 空 | 配置自动更新：`url` + `interval`（秒） |
| `ipv6` | `false` | 是否启用 IPv6 |
| `http_port` | `3080` | 本地 HTTP 代理端口 |
| `socks_port` | `3090` | 本地 SOCKS5 代理端口 |
| `allow_external_connections` | `false` | 允许外部设备经 Wi-Fi 访问本机代理 |
| `vif_only` | `false` | 仅虚拟网接口模式 |
| `block_quic` | `false` | 全局阻止 QUIC/HTTP3，强制 TCP |
| `close_connections_on_policy_change` | `false` | 策略组切换节点时关闭旧连接 |
| `bypass_tunnel_proxy` | `[]` | 绕过隧道代理的域名列表（glob） |
| `real_ip_domains` | `[]` | 不使用 Fake IP 的域名列表（glob） |
| `hide_vpn_icon` | `false` | 隐藏 VPN 图标 |
| `hijack_dns` | `[]` | 劫持的 DNS 请求地址列表（如 `'*'`） |
| `geoip_db_url` / `asn_db_url` | `null` | 自定义 GeoIP / ASN 数据库 URL |
| `proxy_latency_test_url` / `direct_latency_test_url` | `null` | 自定义延迟测试 URL |
| `compat_route` | `false` | 兼容路由模式 |
| `include_all_networks` | `false` | 捕获所有网络流量 |
| `include_apns` / `include_cellular_services` / `include_local_networks` | `false` | 需 `include_all_networks: true` 才生效 |
| `vif_included_routes` / `vif_excluded_routes` | `[]` | 虚拟接口包含/排除的路由（CIDR） |
| `default_subscription_group` | 空 | 添加订阅时默认加入的外部策略组名 |
| `default_proxy_group` | 空 | 添加代理时默认加入的策略组名 |

### 配置块

| 键 | 内容 | 参考文件 |
|----|------|---------|
| `dns` | bootstrap/upstreams/forward/hosts/block_ips 等 | `dns.md` |
| `proxies` | 代理节点列表（协议名作键） | `proxies.md` |
| `policy_groups` | 策略组列表（类型作键） | `policy-groups.md` |
| `rules` | 分流规则列表（结构化对象） | `rules.md` |
| `url_rewrites` | URL 重写列表 | `url-rewrites.md` |
| `header_rewrites` | HTTP 头部重写列表 | `header-rewrites.md` |
| `body_rewrites` | HTTP 消息体重写列表 | `body-rewrites.md` |
| `map_locals` | Map Local 本地映射响应 | `url-rewrites.md` |
| `scriptings` | 脚本列表（5 种类型） | `scripts.md` |
| `mitm` | MITM 解密配置 | `mitm.md` |
| `http_captures` | HTTP 抓包域名列表 | `http-captures.md` |
| `widgets` | 小组件列表 | `widgets.md` |
| `modules` | 模块引用列表 | `modules.md` |

## 最小可用骨架

```yaml
dns:
  bootstrap:
    - system

proxies:
  - shadowsocks:
      name: MyProxy
      server: 127.0.0.1
      port: 443
      method: aes-256-gcm
      password: Password

policy_groups:
  - select:
      name: Select
      policies:
        - MyProxy

rules:
  - domain_suffix:
      match: google.com
      policy: Select
  - geoip:
      match: CN
      policy: DIRECT
      no_resolve: true
  - default:
      policy: Select
```

## 三层优先级：代理 > 策略组 > 全局

`block_quic` 等参数可分别在**代理节点**、**策略组**、**全局**三层设置：代理自身最高，其次策略组，最后全局兜底。均未设置时按协议默认值（TCP 类协议默认阻止 QUIC，UDP 类协议默认放行）。

## 常见排查

1. **YAML 语法**：缩进/冒号/列表横杠错误是最常见解析失败原因。
2. **键名拼写**：Egern 用下划线风格（`policy_groups`、`block_quic`），与 Clash 的 `proxy-groups` 不同；规则/策略组是结构化对象，不是逗号行格式。
3. **规则末尾用 `default` 兜底**（不是 `FINAL`）。
4. **编码**：UTF-8。

## 参考来源

- https://egernapp.com/zh-CN/docs/configuration/example
