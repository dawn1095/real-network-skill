# 其他功能：增强模式 / HTTP API / CLI / 杂项选项

## 增强模式（Enhanced Mode）

Surge 通过创建虚拟网卡（VIF）接管系统流量。

- **Fake IP**：为走代理的域名返回伪造 IP（198.18.0.0/15 内），避免真实 DNS 查询、实现域名分流。
- **TUN / 虚拟网卡**：全局接管 TCP/UDP。
- 组合：`enhanced-mode = fake-ip, rule-tcp`、`rule-tcp`、`rule-udp` 等。
- `interface` 指定网卡，`include-local-networks`、`tun-disable`、`vif-count` 等。

```
enhanced-mode = fake-ip
interface = utun3
fake-ip-filter = *.local
```

- 增强模式是**网关/旁路由**的前提；手工配置路由表更复杂，通常建议开启增强模式。

## HTTP API（外部控制）

Surge 暴露 HTTP API 供其它程序控制（切换策略组、导流等）。

- 在配置中设置监听与密钥，外部通过 HTTP 请求获取状态/下发命令。
- 常用在自动化脚本、面板、快捷指令集成。

## CLI

- Surge Mac 提供 `surge-cli` 命令行工具。
- 典型操作：`surge-cli check-proxy`、`surge-cli switch-profile <name>`（切换配置文件）、查询策略等。
- 适合脚本化、CI、远程管理。

## 托管 / 分离配置回顾

- **托管配置**：`#!MANAGED-CONFIG <url> interval=60`，从 URL 自动更新只读副本。
- **关联/分离配置**：`#!include` 合并独立文件，UI 称"关联配置"。
- 详见 `profile.md`。

## 常用杂项参数（[General]）

| 参数 | 含义 |
|------|------|
| `skip-proxy` | 不被接管的目标（进程/主机） |
| `always-real-ip` | 代理节点强制用真实 IP |
| `hijack-dns` | 劫持 DNS |
| `block-quic` | 阻止 QUIC |
| `force-http-engine-hosts` | 强制 HTTP 引擎的主机 |
| `compatibility-mode` | 兼容旧 API |
| `include-all-networks` | 接管所有网络 |
| `include-local-networks` | 接管本地网络 |
| `all-hybrid` | 全部混合（Mac） |
| `loglevel`, `interface`, `internet-test-url` | 日志/网卡/连通性 |

## 端口转发 / 子网设置 / URL scheme

- **端口转发**：把入站端口转发到内网主机（如远程访问内网服务）。
- **子网设置**（`[Subnet settings]` / `[SSID Setting]`）：按 SSID/子网为不同网络应用不同策略（如在家庭 Wi-Fi 直连）。
- **URL scheme**：`surge://...` / `surge-action://...` 用于配合快捷指令、自动化对 Surge 发命令。

## 相关文件

- 配置结构：`profile.md`
- 最常被引入的托管配置参数：`profile.md` 的"三种配置分离机制"

## 参考来源

- https://manual.nssurge.com/others/...（增强模式/API/CLI/杂项）
- https://kb.nssurge.com/.../gateway（增强模式 + 网关）