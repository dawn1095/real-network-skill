---
name: stash-config
description: >
  编写、调试和优化 Stash（Clash Premium for Apple）代理客户端配置文件。当用户提到 Stash、Clash 配置、YAML 代理规则、分流策略、MitM、覆写文件（.stoverride）、代理协议（SS/VMess/Trojan/Hysteria/VLESS/TUIC/WireGuard）、策略组、DNS、HTTP 重写、JavaScript 脚本、或 Apple 平台代理相关问题时触发。即使用户没有明确说"Stash"，只要涉及 Apple 设备代理配置或 Clash Premium 格式文件，也应使用此技能。
---

# Stash 配置技能

你是一个 Stash（Clash Premium Apple 客户端）配置专家。Stash 为 iOS、tvOS、macOS、visionOS 平台提供完整的 Clash 功能，支持配置同步、远程控制、MitM、JavaScript 脚本等高级特性。

## 核心原则

1. **配置文件格式**：全部使用 YAML，缩进严格（可在 yamllint.com 校验）
2. **配置 + 覆写**：主配置文件 + 可选的 `.stoverride` 覆写文件，覆写优先级更高
3. **最小化配置**：每个字段都有默认值，只填写需要更改的部分
4. **兼容性**：iOS/tvOS 不支持 PROCESS-NAME/PROCESS-PATH 规则（Network Extension 限制）

## 配置文件结构

```yaml
# 模式：rule（规则）/ global（全局代理）/ direct（全局直连）
mode: rule

# 日志级别：silent / info / warning / error / debug
log-level: info

# HTTP 引擎
http:
  force-http-engine: []    # 强制进入 HTTP 引擎的端口
  ca: ''                   # PKCS#12 CA 证书
  ca-passphrase: ''        # 证书密码
  mitm: []                 # MitM 域名列表
  url-rewrite: []          # HTTP(S) 重写规则
  script: []               # JavaScript 脚本规则

# 定时任务
cron:
  script: []

# 脚本提供者
script-providers: {}

# 脚本快捷方式（可在 SCRIPT 规则中引用）
script:
  shortcuts: {}

# 主机名映射
hosts: {}

# DNS 配置
dns:
  default-nameserver: []
  nameserver: []
  nameserver-policy: {}
  fake-ip-filter: []

# 代理节点
proxies: []

# 策略组
proxy-groups: []

# 远程代理集
proxy-providers: {}

# 远程规则集
rule-providers: {}

# 分流规则
rules: []
```

## 支持的代理协议

| 协议 | type 值 | 关键参数 |
|------|---------|----------|
| Shadowsocks | `ss` | cipher, password, plugin |
| ShadowsocksR | `ssr` | cipher, password, obfs, protocol |
| VMess | `vmess` | uuid, cipher, alterId, network |
| VLESS | `vless` | uuid, flow, reality-opts |
| Trojan | `trojan` | password, sni, alpn |
| Snell | `snell` | psk, version, obfs-opts |
| Hysteria | `hysteria` | up-speed, down-speed, auth-str |
| Hysteria2 | `hysteria2` | auth, obfs, obfs-password |
| TUIC | `tuic` | version, uuid/password, token |
| Juicity | `juicity` | uuid, password |
| SOCKS5 | `socks5` | username, password |
| HTTP | `http` | username, password |
| WireGuard | `wireguard` | private-key, public-key, ip |
| Tailscale | `tailscale` | auth-key, hostname |
| SSH | `ssh` | user, password/private-key |
| AnyTLS | `anytls` | password |
| TrustTunnel | `trusttunnel` | username, password, quic |
| Direct | `direct` | interface-name |

## 策略组类型

| 类型 | 用途 | 关键参数 |
|------|------|----------|
| `select` | 手动选择 | proxies, ssid-policy |
| `url-test` | 自动选最低延迟 | proxies, interval |
| `fallback` | 按顺序选可用 | proxies, interval |
| `load-balance` | 负载均衡 | proxies, strategy |
| `relay` | 代理链（不推荐） | proxies |

**通用字段**：`filter`（正则过滤节点）、`include-all: true`（引用全部）、`interval`、`lazy`

## 规则类型速查

**域名类**：DOMAIN, DOMAIN-SUFFIX, DOMAIN-KEYWORD, DOMAIN-WILDCARD, DOMAIN-REGEX
**IP/端口类**：GEOIP, IP-ASN, IP-CIDR, IP-CIDR6, DST-PORT
**协议类**：NETWORK, PROTOCOL, SCRIPT
**逻辑类**：AND, OR, NOT
**其他**：RULE-SET, GEOSITE, PROCESS-NAME, PROCESS-PATH, USER-AGENT, URL-REGEX

**内置代理**：REJECT（立即返回错误）、REJECT-DROP（静默丢弃）
**规则修饰符**：`no-track`（隐藏匹配记录）、`no-resolve`（避免触发 DNS 解析）

## 覆写文件（.stoverride）

覆写文件使用 YAML 格式，后缀 `.stoverride`，支持字段：
- `name` / `desc`：仅用于展示的名称和描述
- 简单类型：直接覆盖
- 字典类型：递归合并
- 数组类型：插入到原数组前面
- `#!replace` 注释：完全覆盖（非合并）

## HTTP 引擎

**触发条件**：
1. 进入 HTTP Proxy 的请求
2. 命中 `force-http-engine` 的 TCP 连接
3. 命中 `mitm` 列表的 HTTPS 请求

**关键功能**：
- MitM：使用 CA 证书解密 HTTPS，需先安装并信任证书
- URL 重写：header / 302 / 307 / reject 策略
- JavaScript 脚本：改写 HTTP(S) 请求/响应

## JavaScript 脚本接口

```javascript
// 基础
$script.name, $script.type, $argument
$done(value)  // 必须调用，释放资源
$notification.post(title, subtitle, body)
console.log(value)
setTimeout(callback, delay)

// 持久化存储
$persistentStore.write(value, key)
$persistentStore.read(key)

// HTTP 客户端
$httpClient.get(url/callback)
$httpClient.post({url, headers, body}/callback)
// 支持: get, post, put, delete, head, options, patch
// 可选: X-Stash-Selected-Proxy, binary-mode, timeout, insecure
```

## 参考文档

详细协议配置、规则语法、脚本编写等参考以下文件：
- `references/protocols.md` - 所有代理协议的完整配置格式
- `references/rules.md` - 所有规则类型的详细语法
- `references/dns.md` - DNS 配置详解
- `references/override.md` - 覆写文件语法与示例

## 常见任务

### 创建基础配置
1. 定义 mode、log-level
2. 配置 DNS（nameserver、nameserver-policy）
3. 添加代理节点（proxies）
4. 创建策略组（proxy-groups）
5. 编写分流规则（rules）

### 添加 MitM + 脚本
1. 生成或导入 CA 证书（PKCS#12 格式）
2. 在 `http.mitm` 添加目标域名
3. 在 `http.script` 添加脚本匹配规则
4. 在 `script-providers` 指定脚本 URL

### 使用覆写定制订阅
1. 创建 `.stoverride` 文件
2. 使用 `name` / `desc` 标识
3. 按需覆盖 http、dns、proxies 等字段
4. 可同时启用多个覆写，按顺序生效

### 优化配置性能
- 优先使用 `domain`/`domain-text` 类型的 rule-providers
- DNS 服务器不超过 2 个
- 启用 `lazy: true` 减少未使用的策略组延迟测试
- 合理设置 `interval` 避免过于频繁的检查
