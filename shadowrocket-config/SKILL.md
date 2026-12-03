---
name: shadowrocket-config
description: >
  编写、调试和优化 Shadowrocket（小火箭）配置文件。当用户提到 Shadowrocket、小火箭、*.conf 格式代理规则、分流策略、规则类型、代理分组、策略组、URL重写、头部重写、正文重写、脚本、模块、HTTPS解密、DNS覆写、Hosts、本地映射、编写本地节点、或 iOS/Apple TV 代理相关问题时触发。即使用户没有明确说"Shadowrocket"，只要涉及 Shadowrocket 格式配置文件或小火箭相关操作，也应使用此技能。
---

# Shadowrocket 配置技能

Shadowrocket（小火箭）是专为 iOS/Apple TV/macOS 开发的网络代理工具，支持多种代理协议和丰富的配置功能。

**官方文档**：https://lowertop.github.io/Shadowrocket/
**懒人配置**：https://raw.githubusercontent.com/LOWERTOP/Shadowrocket/main/lazy.conf
**懒人配置（含策略组）**：https://raw.githubusercontent.com/LOWERTOP/Shadowrocket/main/lazy_group.conf

## 文档结构对照

| 文档章节 | 参考文件 |
|---------|---------|
| 配置文件管理 | `references/config-management.md` |
| 通用参数与隐式参数 | `references/general.md` |
| 规则（类型/策略/优先级） | `references/rules.md` |
| DNS 配置 | `references/dns.md` |
| 代理分组（策略组） | `references/proxy-group.md` |
| URL/头部/正文重写 | `references/rewrite.md` |
| 脚本与模块 | `references/script-module.md` |
| Hosts 与本地映射 | `references/hosts-maplocal.md` |
| HTTPS 解密与证书 | `references/https-certificate.md` |
| 编写本地节点 | `references/local-nodes.md` |

## 配置文件纯文本结构

```ini
[General]
# 通用参数

[Rule]
# 分流规则

[Host]
# 域名映射

[URL Rewrite]
# URL 重写

[Header Rewrite]
# 头部重写

[Body Rewrite]
# 正文重写

[Map Local]
# 本地映射

[Script]
# 脚本

[Proxy Group]
# 代理分组（策略组）

[MITM]
# HTTPS 解密
```

## 常见任务速查

### 创建基础配置
1. 配置 `[General]`（skip-proxy、dns-server 等）
2. 编写 `[Rule]`（域名/IP/端口等规则）
3. 配置 `[Proxy Group]`（策略组）
4. 设置 `[MITM]`（如需 HTTPS 解密）

### 添加重写和脚本
1. 配置 `[URL Rewrite]`、`[Header Rewrite]`、`[Body Rewrite]`
2. 配置 `[Script]` 添加 JavaScript 脚本
3. 配置 `[MITM]` 开启 HTTPS 解密

### 使用模块扩展功能
1. 下载远程模块或新建本地模块
2. 模块优先级高于配置文件
3. 模块 `[MITM]` 部分需加 `%APPEND%`
