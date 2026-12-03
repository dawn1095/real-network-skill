---
name: surge-config
description: >
  编写、调试和优化 Surge（macOS/iOS/Apple TV 网络工具箱）配置文件。当用户提到 Surge、*.conf 配置文件、Profile 配置、托管配置、关联配置、分离配置、#!include、#!REQUIREMENT、[Rule] 分流规则（DOMAIN/DOMAIN-SUFFIX/GEOIP/IP-CIDR/RULE-SET/FINAL）、[Proxy] 代理节点（SS/VMess/Trojan/TUIC/Hysteria2/Snell/SOCKS5/WireGuard/AnyTLS）、策略组（select/url-test/fallback/load-balance）、DNS（[Host]/DoH/DoQ）、重写（[URL Rewrite]/[Header Rewrite]/[Body Rewrite]）、MITM、脚本（[Script]）、模块（sgmodule）、增强模式（Fake IP/TUN）、HTTP API、端口转发、URL scheme 或任何 Surge 代理相关操作时触发。即使用户没有明确说"Surge"，只要涉及 Surge 格式配置文件（surge.conf / .sgmodule）也应使用此技能。
---

# Surge 配置技能

Surge 是一个面向 macOS/iOS/Apple TV 的网络工具箱，用于捕获设备流量、按规则 routing、并通过自研高速引擎转发。其核心功能由**配置文件（Profile）**控制，配置文件是纯文本的 INI 风格文件（UTF-8）。

**官方文档**：https://manual.nssurge.com/（英文）
**中文手册镜像**：https://surge.mitsea.com/
**知识库**：https://kb.nssurge.com/

## 文档结构对照

| 文档章节 | 参考文件 | 说明 |
|---------|---------|------|
| Profile / 配置文件 | `references/profile.md` | [General] 参数、各 Section、托管/关联/分离配置、#!include、#!REQUIREMENT |
| 规则 | `references/rules.md` | [Rule] 全部规则类型、优先级、语法 |
| 代理策略 | `references/policy.md` | [Proxy] 代理协议、内置策略、参数、订阅 |
| 策略组 | `references/policy-group.md` | [Proxy Group] select/url-test/fallback/load-balance/ssid |
| DNS | `references/dns.md` | [Host]、DoH/DoQ、本地 DNS 映射 |
| HTTP 处理 | `references/http-processing.md` | [URL Rewrite]/[Header Rewrite]/[Body Rewrite]、MITM、Mock |
| 脚本 | `references/scripting.md` | [Script] 六类脚本、$httpClient 等 API |
| 模块 | `references/module.md` | .sgmodule、#!arguments、%APPEND%/%INSERT% |
| 其他功能 | `references/others.md` | 增强模式、HTTP API、CLI、杂项选项 |

## 配置文件（Profile）结构

```ini
[General]          # 全局设置：DNS、日志、接口、参数
[Proxy]            # 代理节点（本地/远程/外部 proxy-provider）
[Proxy Group]      # 策略组
[Rule]             # 分流规则（必须包含 FINAL）
[Host]             # 本地 DNS 映射
[URL Rewrite]      # URL 重写
[Header Rewrite]   # 请求/响应头重写
[Body Rewrite]     # 请求/响应体改写（JQ/正则）
[Script]           # 脚本
[MITM]             # HTTPS 解密
[Map Local]        # 本地映射（Mock）
[Module]           # 模块引用
```

任意位置还可以出现：`#!include`（关联/分离配置）、`#!MANAGED-CONFIG`（托管配置）、`#!REQUIREMENT`（强制版本）。

## 匹配机制速览

- **规则**：从第一条到最后一条**按顺序匹配**，列表顶部的规则优先。`FINAL` 规则必须写在 `[Rule]` 段最后，作为默认出口。
- **策略**：规则命中后指向一个策略（节点、内置策略或策略组），策略决定实际出口。
- **DNS**：只有进行 IP 类规则（GEOIP/IP-CIDR/IP-ASN）、FINAL、或 DIRECT 策略时才触发本地 DNS 解析；域名类规则不会。

## 常见任务速查

### 创建基础配置
1. 配置 `[General]`（dns-server、enhanced-mode 等）
2. 编写 `[Proxy]` 节点或 proxy-provider 订阅
3. 配置 `[Proxy Group]` 策略组
4. 编写 `[Rule]`，最后以 `FINAL` 结尾

### 添加重写 + 脚本
1. 配置 `[URL Rewrite]` / `[Header Rewrite]` / `[Body Rewrite]`
2. 配置 `[MITM]` 开启 HTTPS 解密（回调与抓包前提）
3. 配置 `[Script]` 添加 JavaScript 脚本

### 使用模块扩展功能
1. 下载远程模块或新建本地模块（`.sgmodule`）
2. 模块优先级高于主配置
3. 模块中可叠加 `%APPEND%` / `%INSERT%`

## 使用说明

- 回答用户问题时，先通过上面的对照表定位到对应 reference 文件，读取后再作答。
- 涉及 HTTPS 流量处理（重写、MITM、脚本）时，提示用户需先开启 MITM 并配置证书。
- 涉及 IP 类规则与 DNS 交互时，提示 `no-resolve` 参数。
- 配置示例中的服务器地址/密码均为占位符，提示用户替换为真实值。