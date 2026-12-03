# 规则 [Rule]

规则决定每一条连接走哪个策略（节点、内置策略或策略组）。

## 匹配顺序与优先级

- 规则在 `[Rule]` 段中**从上到下按顺序匹配**，列表顶部的规则优先级最高。
- 每一条规则命中即停止匹配，交由命中的策略处理。
- **DOMAIN 类规则最先匹配（无需 DNS 解析）**，其次 IP/GEOIP 类（可能触发 DNS），最后其它类型。
- 必须在最后写 `FINAL` 规则作为默认出口，否则配置不合法。

## 规则组成

每条规则三部分（与 Clash 兼容风格一致）：

```
规则类型, 匹配值, 策略
```

> 注意：Surge 的 `[Rule]` 行**不含行号 `1.` / `2.`** 前缀（那是 UI 里的显示）；直接写类型开头即可。

## 规则类型总览

### 基于域名（最优先，不触发 DNS）

| 类型 | 作用 |
|------|------|
| `DOMAIN` | 精确匹配某域名（含其自身，不含子域名） |
| `DOMAIN-SUFFIX` | 匹配域名及其所有子域名，如 `DOMAIN-SUFFIX,apple.com` 匹配 `apple.com`、`www.apple.com` |
| `DOMAIN-KEYWORD` | 域名中包含某关键字 |
| `DOMAIN-SET` | 匹配一个"域名集合"（专用高效容器，仅含 DOMAIN/DOMAIN-SUFFIX 行） |
| `DOMAIN-WILDCARD` | 用通配符匹配域名（如 `*.example.com`） |
| `GEOIP,CN,policy` | 按 IP 归属地（见 IP 类） |
| `IP-ASN,13335,policy` | 按 IP 归属 ASN |

```ini
[Rule]
DOMAIN-SUFFIX,apple.com,Proxy
DOMAIN,exact.example.com,DIRECT
DOMAIN-KEYWORD,google,DIRECT
DOMAIN-SUFFIX,ads.example.com,REJECT
```

### 基于 IP / 端口（可能触发 DNS 解析）

| 类型 | 作用 |
|------|------|
| `IP-CIDR,192.168.0.0/16,DIRECT` | 目标 IPv4 落在 CIDR 段内 |
| `IP-CIDR6,::1/128,DIRECT` | 目标 IPv6 落在 CIDR 段内 |
| `GEOIP,CN,DIRECT` | 目标 IP 归属国家/地区代码 |
| `IP-ASN,13335,DIRECT` | 目标 IP 归属某 ASN |
| `DEST-PORT,443,policy` | 目标端口 |
| `SRC-IP,..` / `IN-PORT,..` / `PROTOCOL,..` | 源 IP / 本地端口 / 协议 |

> **IP 类规则会触发本地 DNS 解析**。域名类规则不解析。若只想按域名分流、又需避免解析，可用 `no-resolve`（GEOIP/IP-CIDR/IP-ASN 后追加 `,no-resolve`）。

### 基于 HTTP 头 / 请求

| 类型 | 作用 |
|------|------|
| `USER-AGENT,*MicroMessenger*` | 按 User-Agent（仅对 HTTP/HTTPS 请求生效） |
| `URL-REGEX,^https?://...` | 按 URL 正则 |
| `HEADER,X-Custom,value` | 按自定义请求头 |

### 基于进程 / 系统

| 类型 | 作用 |
|------|------|
| `PROCESS-NAME,Wechat` | 按发起请求的进程名（macOS/iOS 视情况） |

### 基于逻辑组合

| 类型 | 作用 |
|------|------|
| `AND,(r1),(r2),policy` | 所有子规则都匹配才命中 |
| `OR,(r1),(r2),policy` | 任一子规则匹配即命中 |
| `NOT,(r1),policy` | 子规则**不**匹配才命中 |

用法示例：
```ini
AND,((DOMAIN,apple.com),(GEOIP,CN)),DIRECT
```

### 基于环境 / 其它

| 类型 | 作用 |
|------|------|
| `FINAL` | 默认出口（必须为最后一条） |
| `RULE-SET,https://...,policy` | 引用外部规则集（文本 URL 或内置 `Bilibili`、`Caiyun` 等） |
| `SCRIPT,js-function,policy` | 用脚本函数判断（见 scripting.md） |
| `PROTOCOL,quic,REJECT` | 按协议 |
| `SUBNET,192.168.0.0/16,policy` | 按来源网络（网卡子网） |
| `SSID,"name",policy` | 按 Wi-Fi SSID |

## RULE-SET 与规则集

规则集是把一批规则放在一个独立文件里：

```
RULE-SET,https://raw.example.com/rules.txt,TYPE_策略
```

- 规则集文件内容即为普通 `[Rule]` 行（不含 `[Rule]` 头）。
- `RULE-SET` 可包含**所有类型**的子规则，执行效率与直接写在主配置一致。
- 参数：
  - `no-resolve`：匹配该集合时跳过 DNS 解析。
  - `extended-matching`：让集合内域名规则同时匹配 SNI 和 HTTP Host 头。
- **嵌入式规则集（Inline Ruleset）**：直接把一组规则按优先级用 `AND`/`OR` 内联，适用于 UI 生成。
- Surge 内置若干知名集合可用（如 `RULE-SET,Bilibili,Proxy`）。

## DOMAIN-SET 与 RULE-SET 的区别

| 项 | DOMAIN-SET | RULE-SET |
|----|-----------|----------|
| 内容限制 | 仅 DOMAIN / DOMAIN-SUFFIX | 可含任意类型规则 |
| 匹配效率 | 用专门的哈希/优化逻辑，**更快** | 与主规则判定一致 |
| 适用场景 | 大型纯域名拦截/分流列表 | 混合规则、带 IP/GEOIP 的列表 |

## FINAL 规则

```
FINAL,Proxy
```

- 在 `[Rule]` 段最后，处理所有未被上面规则命中的请求。
- 它的策略可以是节点、内置策略（`DIRECT`/`REJECT`）或策略组。
- 触发顺序：所有规则不命中后才走 FINAL，此时若有 IP 需求会触发 DNS 解析。

## 实战要点 / 避坑

1. **顺序敏感**：把最常命中、成本最低的规则放前面；`DOMAIN` 类放最前避免无谓解析。
2. **`GEOIP,CN` 通常配合 `DOMAIN-SUFFIX` 兜底**，如 `GEOIP,CN,DIRECT` 放在域名规则之后、FINAL 之前。
3. **广告拦截**多用 `DOMAIN-SUFFIX,...,REJECT` + 规则集，避免链路负担。
4. **测试流程**：因为规则按序，改动后建议逐条验证（可用 HTTP API 或触发对应域名）。
5. **DNS 泄漏**：不希望域名被本地解析就加 `no-resolve` 或用域名规则 + 远端 DNS。
6. 规则里 **不能用 `1.` 前缀**（Clash 风格是显示下标，Surge 文件里不写）。

## 相关文件

- 策略目标：`policy.md` / `policy-group.md`
- 规则脚本：`scripting.md`
- 规则集数据结构、DNS 交互：`dns.md`
- 杂项参数（如 `hijack-dns`、`always-real-ip`）：`others.md`

## 参考来源

- https://manual.nssurge.com/rules/overview.html（规则组成与顺序）
- https://manual.nssurge.com/rules/final.html（FINAL）
- https://surge.mitsea.com/rule/ruleset（规则集参数）
- https://kb.nssurge.com/.../understand-surge（RULE-SET vs DOMAIN-SET）