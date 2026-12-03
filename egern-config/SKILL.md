---
name: egern-config
description: >
  编写、调试和优化 Egern（iOS/Apple TV 网络工具）的 Profile.yaml 配置。当用户提到 Egern、Profile.yaml、egern.yaml、YAML 配置、代理节点（proxies，Shadowsocks/Trojan/Hysteria2/Vmess/Vless/WireGuard/TUIC/AnyTLS 等）、策略组（policy_groups，select/auto_test/smart/fallback/load_balance/external/conditional）、分流规则（rules）、URL/头部/消息体重写（url_rewrites/header_rewrites/body_rewrites）、Map Local、HTTPS 解密（MITM）、脚本（scriptings）与 JavaScript API、模块（modules，含 Surge 模块转换）、小组件（widgets/DSL）、DNS（bootstrap/forward/hosts）、HTTP 抓包、URL Scheme 或任何 Egern 相关操作时触发。只要涉及 Egern YAML 配置或 iOS 代理网络处理，即使用户没有明确说"Egern"也应使用此技能。
---

# Egern 配置技能

Egern 是一款 iOS/Apple TV 网络工具，用于代理、拦截和修改网络流量。配置以 **YAML** 格式保存在 `Profile.yaml`。

**官方文档**：https://egernapp.com/zh-CN/docs/intro/（中文）/ https://egernapp.com/docs/intro/（英文）

## 格式要点（与 Clash/Surge 的关键差异）

1. **顶层键扁平**：`dns`、`proxies`、`policy_groups`、`rules`、`url_rewrites`、`header_rewrites`、`body_rewrites`、`map_locals`、`scriptings`、`mitm`、`http_captures`、`widgets`、`modules` 直接位于顶层，**没有 `general:` 包裹**。
2. **类型作键的结构化 YAML**：代理项以协议名作键（`- trojan: {...}`）、策略组以类型作键（`- select: {...}`，成员字段为 `policies`）、规则以类型作键（`- domain_suffix: {match, policy}`）。**不是**逗号行格式。
3. **规则兜底用 `default`**（没有 `FINAL`）；规则按配置顺序首个命中生效。
4. **键名小写下划线**：`policy_groups`、`block_quic`、`auto_test`、`load_balance`。
5. **兼容性**：支持导入 **Surge 规则集**（rule-set）与 **Surge 模块**；模块转换工具 https://gen.egernapp.com/ 。

## 文档结构对照

| 主题 | 参考文件 | 说明 |
|------|---------|------|
| 配置总览 / 顶层键清单 | `references/profile.md` | 全部顶层键、默认值、最小骨架 |
| 代理 proxies | `references/proxies.md` | 14 种协议字段、Reality/ShadowTLS/transport、prev_hop 代理链 |
| 策略组 policy_groups | `references/policy-groups.md` | 7 种类型、订阅 urls/filter/flatten、conditional 条件组 |
| 规则 rules | `references/rules.md` | 全部规则类型、逻辑组合 and/or/not、no_resolve |
| DNS | `references/dns.md` | bootstrap/upstreams/forward/hosts/block_ips/ECS |
| 模块 modules | `references/modules.md` | 模块引用与文件格式、compat_arguments 参数替换、env_schema |
| HTTP 抓包 | `references/http-captures.md` | http_captures includes/excludes |
| URL 重写 + Map Local | `references/url-rewrites.md` | 重定向/透明转发/拦截、map_locals 本地响应 |
| 头部重写 | `references/header-rewrites.md` | add/replace/delete、request/response |
| 消息体重写 | `references/body-rewrites.md` | request/response_regex、request/response_jq |
| 脚本 scriptings | `references/scripts.md` | 5 种脚本类型与字段、超时/body 限制 |
| JavaScript API | `references/javascript-api.md` | ctx 全家桶：http/storage/notify/ssh/respond/abort、返回值规则 |
| 小组件 widgets | `references/widgets.md` | 配置字段与 JSON DSL 完整规范 |
| 环境变量 env | `references/env.md` | 定义位置、ctx.env、优先级 模块>小组件>脚本 |
| HTTPS 解密 mitm | `references/mitm.md` | CA 证书、hostnames、QUIC 绕过 |
| 常见问题 | `references/faq.md` | 激活、设备限制、规则/策略关系、Surge 兼容 |
| URL Scheme | `references/url-scheme.md` | egern:/ 自动化指令全集 |

## Profile.yaml 最小骨架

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

## 核心机制速览

- **三层优先级：代理 > 策略组 > 全局**（`block_quic` 等）；均未设置时按协议默认值（TCP 类协议默认阻止 QUIC，UDP 类默认放行）。
- **MITM 前置**：Header/Body 重写、HTTP 脚本、抓包处理 HTTPS 流量前，须配置并信任 CA 证书且域名在 `mitm.hostnames` 中。
- **QUIC 绕过**：QUIC/HTTP3 会绕过 MITM；需要解密时设 `block_quic` 强制 TCP。
- **IP 类规则**（geoip/ip_cidr/ip_cidr6/asn）默认触发 DNS 解析，`no_resolve: true` 可关闭。
- **代理链**：`prev_hop` 字段构建 前置代理 → 当前代理 → 目标。
- **环境变量优先级**：模块 > 小组件 > 脚本，脚本中经 `ctx.env` 访问。

## 常见任务速查

### 创建基础配置
1. 新建/导入 `Profile.yaml`（参考 `profile.md` 最小骨架）
2. `proxies` 配置节点（协议名作键，见 `proxies.md`），或经策略组 `urls` 挂订阅
3. `policy_groups` 组织节点（类型作键，见 `policy-groups.md`）
4. `rules` 分流，末尾 `default` 兜底
5. 保存后在 Egern 中加载

### 配置重写 / 脚本（HTTPS）
1. `mitm` 配置 CA 与 `hostnames` 并信任证书（`mitm.md`）
2. `url_rewrites` / `header_rewrites` / `body_rewrites` / `map_locals` 静态改写
3. `scriptings` 五类脚本动态处理（`scripts.md`），API 见 `javascript-api.md`

### 使用模块 / 小组件 / 自动化
1. `modules` 引用远程模块（支持 Surge 模块），`compat_arguments` 参数化（`modules.md`）
2. `generic` 脚本 + `widgets` 渲染小组件（DSL 见 `widgets.md`）
3. `egern:/` URL Scheme 自动化（`url-scheme.md`）

## 使用说明

- 回答问题时先按对照表定位 reference 文件，读取后作答；本文档基于官方文档整理（2026-10 全量核对）。
- 涉及 HTTPS 处理时提示 MITM 前置条件；涉及 IP 规则时提示 `no_resolve`。
- 示例中的服务器/密码均为占位符，提示用户替换为真实值。
