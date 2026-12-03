---
name: clashverge-config
description: >-
  编写、调试和优化 Clash Verge Rev（基于 Mihomo 内核的跨平台代理客户端）的订阅配置与扩展。当用户提到
  Clash Verge、Clash Verge Rev、clash-verge、订阅（profile）、编辑规则/前置规则/后置规则、扩展配置（旧称
  Merge 配置）、扩展脚本（旧称 Script 配置）、全局扩展/订阅扩展、配置生成执行链路、自定义规则脚本
  （main/config/profileName）、GEOSITE/RULE-SET/MATCH 分流、链式代理（proxy chain、dialer-proxy、机场+家宽）、
  编辑节点、剔除高倍率节点，或 Mihomo YAML 配置经 Verge 覆写/合并时触发。即使用户没有明确说"Clash Verge"，
  只要涉及 Verge 的扩展、脚本、链式代理或可视化编辑（编辑规则、编辑节点、编辑扩展），也应使用此技能。
---

# Clash Verge 配置技能

Clash Verge Rev 是基于 Tauri + Mihomo 内核的跨平台 GUI 代理客户端。订阅（profile）本身是 Mihomo 格式的 YAML 配置；Verge 在其上叠加「应用设置 + 扩展配置 + 扩展脚本」的执行链路，生成最终交给内核运行的配置。

**官方文档**：https://www.clashverge.dev/

## 文档结构对照

| 文档章节 | 参考文件 | 官方链接 |
|---------|---------|---------|
| 自定义规则 | `references/rules.md` | https://www.clashverge.dev/guide/rules.html |
| 扩展配置与脚本 | `references/extend.md` | https://www.clashverge.dev/guide/extend.html |
| 链式代理 | `references/proxy-chain.md` | https://www.clashverge.dev/guide/proxy_chain.html |
| 自定义脚本 | `references/script.md` | https://www.clashverge.dev/guide/script.html |

## 配置生成执行链路（关键机制）

```
订阅原文 → 应用设置 → 全局扩展配置 → 全局扩展脚本 → 订阅扩展配置 → 订阅扩展脚本 → 应用设置回写
```

- 扩展可覆盖订阅中的任何字段，但**应用接管字段**（端口、mode、secret、tun 等）在链路末尾被应用写回，扩展写入的值被丢弃（完整清单见 `references/extend.md`）。
- 设置页选项优先级高于订阅原文与扩展。

## 规则匹配机制

- 规则**从上到下**依次匹配，命中第一条即停止；`MATCH` 兜底规则必须放在最后。
- 自定义规则插入位置：**前置规则**（优先级最高，推荐）/ **后置规则**（在订阅规则之后生效）。
- 「编辑规则」「编辑节点」处的修改**不会**随订阅更新而失效，可安全保存自定义配置。

## 版本注意（Changelog）

- v1.7.x：`Merge配置` 改名 `扩展配置`，prepend/append 移至可视化编辑器（如 prepend-rules → 「编辑规则」中的 prepend），扩展配置仅用于覆写/合并；`Script配置` 改名 `扩展脚本`。
- v1.7.3：扩展脚本 `main` 新增第二参数 `profileName`（当前处理的配置文件名）。
- 链式代理功能需要 **v2.4.5+**。

## 常见任务速查

### 添加自定义分流规则
1. 右键订阅 → 「编辑规则」，自定义规则加到**前置规则**
2. 规则类型与示例见 `references/rules.md`；策略可选 `DIRECT` / `REJECT` / 代理组名称
3. IP 类规则（GEOIP/IP-CIDR/RULE-SET）末尾加 `no-resolve`，避免触发额外 DNS 解析

### 让某字段对所有/某个订阅生效（覆写）
1. 右键配置卡片 → 「编辑扩展/脚本」：通用字段写**全局扩展配置**，个例写**订阅扩展配置**
2. 合并顺序、应用接管字段清单与官方示例见 `references/extend.md`

### 用脚本批量修改配置
1. 扩展脚本入口为 `function main(config, profileName)`，返回修改后的 config
2. JS 沙箱（boa_engine）**不支持网络 IO、文件 IO**；API 清单与完整示例见 `references/script.md`

### 配置链式代理（机场节点 + 家庭宽带）
1. 需 Clash Verge Rev **v2.4.5+**；右键订阅 → 「编辑节点」，添加家宽 `http://` / `socks5://` 入口或出口节点
2. 按顺序点击节点名称加入代理链（**入口在上、出口在下**），详见 `references/proxy-chain.md`

## 使用说明

- 回答用户问题时，先通过上面的对照表定位 reference 文件，读取后再作答。
- 区分「改订阅原文」与「扩展覆写」：会随订阅更新失效的改动，应引导到编辑规则 / 编辑节点 / 扩展。
- 写扩展或脚本前对照应用接管字段清单，避免写入被链路末尾静默丢弃（应用会弹提示并记入扩展卡片日志）。
- 配置示例中的服务器地址 / 用户名 / 密码均为占位符，提示用户替换为真实值。
