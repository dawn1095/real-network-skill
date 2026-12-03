# 规则

官方文档：https://nsloon.app/docs/Rule/ （子页：domain_rule、ip_rule、http_rule、port_rule、process_rule、protocol_rule、logic_rule、final_rule、sub_rule）

规则用于判断请求应使用哪个策略，策略再决定最终节点。格式：`类型,匹配内容,策略`。

## 匹配优先级（Loon 3.0.3+）

1. 目标地址为域名时，先匹配域名规则
2. 域名规则未命中时，再解析 DNS 并匹配 IP 规则
3. 其他规则按配置顺序匹配，越靠前优先级越高
4. 规则来源优先级：**本地规则 > 插件规则 > 订阅规则**
5. 全部未命中时，使用 `FINAL` 指定的策略

## 查询性能

Loon 支持百万级规则，LRU 缓存近期结果，命中时耗时接近 0 ms。

| 规则类型 | 耗时 | 数量 |
|---|---|---:|
| `DOMAIN`、`DOMAIN-SUFFIX` | 1 ms 内 | 20 万 |
| `DOMAIN-WILDCARD`（build 1008+） | 平均 0.031 ms / P99 0.110 ms | 5 万 |
| `IP-CIDR` | 1 ms 内 | 10 万 |
| `IP-CIDR6` | 1–2 ms | 4 千 |
| `IP-ASN` | 1 ms 内 | 5 千 |

`DOMAIN`、`DOMAIN-SUFFIX`、`IP-CIDR`、`IP-CIDR6`、`GEOIP`、`IP-ASN`、端口和协议规则受数量影响较小；`DOMAIN-WILDCARD` 受表达式复杂度影响；`DOMAIN-KEYWORD`、`USER-AGENT`、`URL-REGEX` 随数量和复杂度增加耗时。**优先选择前一类规则。**

---

## 域名规则

官方文档：https://nsloon.app/docs/Rule/domain_rule

### DOMAIN
精确匹配完整域名。
```ini
DOMAIN,google.com,proxy
```

### DOMAIN-SUFFIX
匹配域名后缀；`apple.com` 匹配 `icloud.apple.com`，不匹配 `app-apple.com`。
```ini
DOMAIN-SUFFIX,apple.com,proxy
```

### DOMAIN-KEYWORD
匹配域名中包含的关键词。
```ini
DOMAIN-KEYWORD,apple,proxy
```

### DOMAIN-WILDCARD（build 1008+）
Glob 通配符匹配完整域名，不区分大小写，支持 `*`（零或多个字符，可跨 `.`）、`?`（恰好一个字符）、`[...]`（字符集合/范围，`[!abc]`/`[^abc]` 取反）。
```ini
DOMAIN-WILDCARD,*.example.com,proxy        # a.example.com、a.b.example.com；不匹配 example.com
DOMAIN-WILDCARD,api?.example.com,proxy     # api1.example.com；不匹配 api12.example.com
DOMAIN-WILDCARD,node[0-9].example.com,proxy
```

## IP 规则

官方文档：https://nsloon.app/docs/Rule/ip_rule

```ini
IP-CIDR,118.89.204.198/32,no-resolve   # IPv4
IP-CIDR6,2402:4e00:1200:ed00:0:9089:6dac:96b6/128   # IPv6
GEOIP,cn,DIRECT                        # 按 MMDB 国家/地区
IP-ASN,4134,DIRECT,no-resolve          # 按 ASN
```

**`no-resolve`**：只匹配目标地址已是 IP 的请求，不为域名执行 DNS 查询；纯 IP 规则建议添加，减少无谓 DNS 请求。

## HTTP 规则

官方文档：https://nsloon.app/docs/Rule/http_rule

仅匹配 HTTP 和 HTTPS 请求。

```ini
URL-REGEX,^http://google\.com,PROXY   # 正则匹配请求 URL
USER-AGENT,Apple*,DIRECT              # 匹配 User-Agent，支持通配符
```

## 端口规则

官方文档：https://nsloon.app/docs/Rule/port_rule （Loon 3.1.7+）

支持单个端口、闭区间和比较表达式（`443`、`80-443`、`>=443`）。

```ini
SRC-PORT,443,DIRECT
DEST-PORT,80-443,DIRECT
DEST-PORT,>=443,DIRECT
```

## 进程规则（仅 macOS）

官方文档：https://nsloon.app/docs/Rule/process_rule

`PROCESS-NAME,表达式,策略` 按发起请求的可执行文件名称或路径匹配，**仅在 macOS 生效**；iOS/tvOS 忽略，含进程条件的整条逻辑规则也被忽略。

| 表达式形式 | 匹配方式 | 示例 |
|---|---|---|
| 不以 `/` 开头 | 可执行文件名称，不区分大小写，精确/通配 | `curl`、`*Helper*` |
| 以 `/` 开头、不以 `/` 结尾 | 完整路径，区分大小写，精确/通配 | `/usr/bin/curl`、`/Applications/*.app/Contents/MacOS/*` |
| 以 `/` 开头并以 `/` 结尾 | 字面目录前缀，区分大小写，通配符不生效 | `/Applications/Google Chrome.app/` |

通配语义为 `fnmatch`（`*` 可跨 `/`、`?` 一个字符、`[abc]`/`[0-9]` 集合/范围），不是正则；反斜杠是普通字符。表达式含逗号时用双引号包围。进程规则不因表达式更精确获得额外优先级，需要优先执行就放前面。

```ini
PROCESS-NAME,curl,DIRECT
PROCESS-NAME,/Applications/Google Chrome.app/,PROXY
```

## 协议规则

官方文档：https://nsloon.app/docs/Rule/protocol_rule （Loon 3.1.7+）

支持 `HTTP`、`HTTPS`、`TCP`、`QUIC`、`STUN`、`UDP`。

```ini
PROTOCOL,STUN,REJECT
```

## 逻辑规则

官方文档：https://nsloon.app/docs/Rule/logic_rule （Loon 3.1.7+）

同时包含域名和 IP 子规则时，建议把 IP 规则放在后面，减少不必要的 DNS 查询。

```ini
AND,((DOMAIN-SUFFIX,example.com),(DEST-PORT,443),(GEOIP,CN)),DIRECT
OR,((DOMAIN-SUFFIX,example.com),(DEST-PORT,443),(GEOIP,CN,no-resolve)),DIRECT
NOT,((AND,((DOMAIN-SUFFIX,example.com),(DEST-PORT,443),(GEOIP,CN)))),DIRECT
```

`NOT` 只能包含一个子规则；可嵌套。

## FINAL

官方文档：https://nsloon.app/docs/Rule/final_rule

```ini
FINAL,DIRECT
```

## 订阅规则

官方文档：https://nsloon.app/docs/Rule/sub_rule

远程规则集合，文件中每行使用 Loon 支持的规则语法：

```ini
https://raw.githubusercontent.com/Loon0x00/LoonExampleConfig/master/Rule/ExampleRule.list,PROXY
```

---

## 完整规则配置示例

```ini
[Rule]
# 域名规则
DOMAIN,google.com,Proxy
DOMAIN-SUFFIX,apple.com,DIRECT
DOMAIN-KEYWORD,google,Proxy
DOMAIN-WILDCARD,*.example.com,Proxy

# IP 规则
IP-CIDR,192.168.0.0/16,DIRECT,no-resolve
GEOIP,CN,DIRECT
IP-ASN,4134,DIRECT,no-resolve

# HTTP 规则
URL-REGEX,^https?:\/\/.*\.ads\.com,REJECT
USER-AGENT,AppleNews*,Proxy

# 端口 / 协议规则
DEST-PORT,53,DIRECT
PROTOCOL,QUIC,REJECT

# 逻辑规则
AND,((DOMAIN-SUFFIX,example.com),(GEOIP,CN)),DIRECT

# 订阅规则
https://example.com/rules.list,Proxy

# 兜底
FINAL,Proxy
```
