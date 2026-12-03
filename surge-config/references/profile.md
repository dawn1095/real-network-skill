# Profile / 配置文件

Surge 的核心功能由配置文件（Profile，扩展名常为 `.conf`）控制。文件为**纯文本**（UTF-8），采用类似 INI 的 `[Section]` + `键 = 值` 结构，`#` 或 `;` 开头为注释。

## 基本语法规则

- 每个 Section 用 `[Section Name]` 方括号声明，后跟该部分的键值对。
- 键值对格式：`键 = 值`（`=` 两边空格可有可无）。
- 布尔值写法：`true` / `false`（大小写均可，等价于 `YES`/`NO` 或 `1`/`0` 部分参数）。
- 注释：行首 `#` 或 `;`。
- 字符串值含空格/特殊字符时可用引号包裹（部分参数支持）。

## 配置文件的 Section 一览

| Section | 作用 |
|---------|------|
| `[General]` | 全局设置（DNS、日志、虚拟网卡、监听端口、远程控制等） |
| `[Proxy]` | 声明代理节点（本地节点 + 外部节点订阅） |
| `[Proxy Group]` | 定义策略组 |
| `[Rule]` | 分流规则（必须以 `FINAL` 结尾） |
| `[Host]` | 本地 DNS 映射（支持通配符、别名、自定义 DNS） |
| `[URL Rewrite]` / `[Header Rewrite]` / `[Body Rewrite]` | HTTP 处理 |
| `[Script]` | 脚本（http-request/http-response/cron/event/rule/dns） |
| `[MITM]` | HTTPS 解密配置 |
| `[Map Local]` | 本地响应映射（Mock） |
| `[Module]` | 引用模块 |
| `[Snell Server]` / `[Subnet Settings]` / `[SSID Setting]` 等 | 特殊用途 |

除此之外还有几个**行级指令**（可出现在文件任意位置）：

- `#!include` —— 关联/分离配置（import 其它文件的内容）
- `#!MANAGED-CONFIG <url> interval=60` —— 托管配置
- `#!REQUIREMENT expansion=1.8` —— 强制最低版本
- `#!INHERIT` / 其它 `#!` 指令用于模块和参数化。

## [General] 常用键

| 键 | 含义 |
|----|------|
| `loglevel` | 日志级别：`error` / `warning` / `info` / `verbose` / `debug` |
| `dns-server` | DNS 服务器（逗号分隔），如 `223.5.5.5, 8.8.8.8` |
| `encrypted-dns-server` | 加密 DNS 服务（DoH/DoQ，`https://x` 或 `quic://x`） |
| `extern` | 指定时 Surge 将 DNS 查询交给系统的 external 解析 |
| `exclude-simple-hostnames` | `true` 时不解析单标签主机名（无需 DNS 的本地服务） |
| `enhanced-mode` | 增强模式类型：`fake-ip` / `redir-host` / `rule-tcp` / `rule-udp`，可多个逗号组合（如 `fake-ip, rule-tcp`） |
| `fake-ip-filter` | 排除在 fake-ip 之外的域名（仍走真实 IP） |
| `proxy-test-url` | 策略组测试默认 URL（如 `http://cp.cloudflare.com/generate_204`） |
| `proxy-test-timeout` | 测速超时（秒） |
| `ipv6` | `true` / `false` 是否接管 IPv6 |
| `http-listen` / `socks5-listen` | 开启 HTTP/SOCKS5 监听代理的地址:端口 |
| `network-framework` | `true` 时使用 Network.framework |
| `always-real-ip` | `true` 时对代理节点强制使用真实 IP |
| `skip-proxy` / `skip-proxy-address` | 不被代理接管的主机/进程 |
| `include-all-networks` | `true` 时全局接管全部网络 |
| `internet-test-url` | 网络连通性测试 URL |
| `hijack-dns` | 劫持普通 DNS 请求 |
| `block-quic` | 阻止 QUIC（强制走代理的 TCP） |
| `force-http-engine-hosts` | 强制使用 HTTP 引擎的主机 |
| `compatibility-mode` | 兼容模式（旧 API） |
| `interface` / `handshake-timeout` / `tcp-idle-connection` 等 | 网络调优 |
| `warning-log-interval` | 日志输出间隔 |
| `ssl-server-verification` | SSL 服务器校验 |
| `find-process` / `system-extend-range` | 进程识别相关 |

> 具体键很多，遇到不确定的参数应以官方手册 `[General]` 为准；永远不要在一份配置里堆砌本表未经验证的键。

## 三种"配置分离"机制（Profile 核心）

### 1. 托管配置（Managed Profile）
从 URL 自动更新一份只读配置：

```
#!MANAGED-CONFIG http://test.com/surge.conf interval=60
```

- `interval` 单位**分钟**，最小 1，默认 24 小时。
- 代理机场订阅即为托管配置的典型用法。
- 托管配置会被缓存为一个只读副本。

### 2. 关联 / 分离配置（Detached / Linked Profile）

把配置的某个 Section 分离到另一个文件，主文件通过 `#!include` 引用；UI 层称为"关联配置"：

```
#!include /path/to/nodes.conf
#!include https://example.com/rules.txt
```

- 每个 `#!include` 的文件内容会被**合并**进当前文件所在位置。
- 支持本地路径（Mac）与 URL。
- 常用来把节点、规则等拆分成独立文件，便于维护和分享。

### 3. 参数化 / 模块（#!REQUIREMENT 与参数）

```
#!REQUIREMENT expansion=1.8
```

- `expansion` 声明需要支持"参数表"特性的最低版本。

## 模块（.sgmodule）

模块以 `.sgmodule` 结尾，本质是配置片段，通过 `[module]` 或在导入时生效：

- `#!name`、`#!desc`：名称与描述。
- `#!arguments <表格>`（YAML/键值）提供参数预设。
- 模块可与主机配置用 `%APPEND%` / `%INSERT%` / `%REPLACE%` 组合叠加。
- 用 `#!MODULE` 声明模块身份。详见 `module.md`。

## [Host] 本地 DNS 映射

```
[Host]
*.local = 127.0.0.1
example.com = server:system
```

- 值可为 IP、`server:system`、`server:syslib`、对应 map 等。
- 支持通配符 (`*`)、别名和自定义 DNS 服务器，优先级高于远程 DNS。

## 快速排查 Profile 问题

1. **语法**：检查 Section 名是否有拼写错误、括号是否闭合、`#` 注释是否被当成了规则。
2. **优先级**：模块 > 主配置；`#!include` 内容合并到所在位置。
3. **[Rule] 必须有 FINAL**：否则配置不完整，Surge 会报错。
4. **`#!MANAGED-CONFIG` 只读**：需改动时复制为本地分离配置再编辑关联的托管 section。
5. **编码**：必须 UTF-8，避免中文乱码导致规则解析失败。

## 相关文件

- 规则：`rules.md`
- 代理：`policy.md` / `policy-group.md`
- DNS：`dns.md`
- 其它 Section：`others.md`

## 参考来源

- https://manual.nssurge.com/profile/...（[General] 各键定义）
- https://kb.nssurge.com/...（Detached Profile / Managed Profile 指南）
- https://surge.mitsea.com/（中文手册镜像）