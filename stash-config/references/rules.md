# 规则类型完整参考

规则按照从上到下的顺序匹配。可在规则末尾添加 `no-track` 隐藏匹配记录。

**内置代理**：REJECT（立即返回错误）、REJECT-DROP（静默丢弃）

---

## 基于域名

### DOMAIN
完全匹配域名。
```
DOMAIN,google.com
```
匹配 `google.com`，不匹配 `www.google.com`。

### DOMAIN-SUFFIX
匹配域名后缀。
```
DOMAIN-SUFFIX,google.com
```
匹配 `google.com` 和 `www.google.com`。

### DOMAIN-KEYWORD
关键词匹配域名。
```
DOMAIN-KEYWORD,google
```
匹配 `google.com` 和 `google.jp`。

### DOMAIN-WILDCARD
通配符匹配，支持 `*` 和 `?`。
```
DOMAIN-WILDCARD,*.google.com
```
`*` 匹配任意字符，`?` 匹配一个字符。

### DOMAIN-REGEX
正则表达式匹配域名。
```
DOMAIN-REGEX,^.*\.google\.com$
```

---

## 基于 IP / 端口

### GEOIP
通过 MaxMind GeoIP 匹配国家代码。
```
GEOIP,CN,DIRECT
GEOIP,CN,DIRECT,no-resolve
```
`no-resolve` 避免触发 DNS 解析。

### IP-ASN
通过 IP 自治系统编号匹配。
```
IP-ASN,714,Proxy
```

### IP-CIDR / IP-CIDR6
IP CIDR 范围匹配。
```
IP-CIDR,192.168.1.0/24,DIRECT
IP-CIDR,192.168.1.0/24,DIRECT,no-resolve
```

### DST-PORT
目标端口匹配。
```
DST-PORT,80,DIRECT
```

---

## 基于协议

### NETWORK
匹配网络类型。
```
NETWORK,tcp,DIRECT
NETWORK,udp,Proxy
```

### PROTOCOL
细粒度协议判断。
支持：TCP, UDP, HTTP, TLS, QUIC, STUN

```
PROTOCOL,QUIC,REJECT
```

---

## 基于进程（仅 macOS）

### PROCESS-NAME
进程名称匹配（支持通配符和路径）。
```
PROCESS-NAME,Telegram,Proxy
PROCESS-NAME,Google*,Proxy
PROCESS-NAME,/usr/bin/ssh,Proxy
PROCESS-NAME,/Applications/ChatGPT.app/,Proxy
```

⚠️ iOS/tvOS 不支持此规则。

### PROCESS-PATH
进程路径匹配。
```
PROCESS-PATH,/Applications/Telegram.app/Contents/MacOS/Telegram,Proxy
```

⚠️ iOS/tvOS 不支持此规则。

---

## 逻辑规则

### AND
同时满足多个子规则。
```
AND,((#Rule1), (#Rule2), (#Rule3)...),PROXY
```

示例：
```
AND,((IP-CIDR,192.168.1.110,no-resolve), (DOMAIN-SUFFIX,example.com)),DIRECT
```

### OR
满足其中一个子规则。
```
OR,((#Rule1), (#Rule2), (#Rule3)...),PROXY
```

### NOT
对规则取反。
```
NOT,((#Rule1)),PROXY
```

组合使用：
```
AND,((NOT,((SRC-IP,192.168.1.110))),(DOMAIN,example.com)),DIRECT
```

---

## 其他复合类型

### RULE-SET
引用规则集合（推荐用于大量规则）。
```
RULE-SET,proxy-domain,Proxy
```

### GEOSITE
引用 v2fly domain-list-community 域名列表。
```
GEOSITE,twitter,Proxy
```

⚠️ 首次使用需从 github.com 加载数据。

### SCRIPT
通过 Python 表达式匹配请求。
```
SCRIPT,quic,REJECT
```

可用变量：
```json
{
  "network": "tcp/udp",
  "host": "string",
  "dst_ip": "string",
  "dst_port": "number",
  "src_ip": "string",
  "src_port": "number"
}
```

可用函数：
```python
resolve_ip(host) -> str
in_cidr(ip, cidr) -> bool
geoip(ip) -> str
ipasn(ip) -> int
match_provider(name) -> bool
match_geosite(name) -> bool
```

在 `script.shortcuts` 中定义快捷方式：
```yaml
script:
  shortcuts:
    quic: network == 'udp' and dst_port == 443
    udp-cn: network == 'udp' and geoip(dst_ip if dst_ip != '' else resolve_ip(host)) == 'CN'
```

### USER-AGENT
通过 User-Agent 请求标头匹配。
```
USER-AGENT,AppleNews*,PROXY
```

### URL-REGEX
正则表达式匹配链接。
```
URL-REGEX,^https?:\/\/www\.amazon\.com\/(Amazon-Video|gp\/video)\/,PROXY
```

---

## 规则集（rule-providers）

```yaml
rule-providers:
  proxy-domain:
    behavior: domain      # domain / domain-text / ipcidr / ipcidr-text / classical
    url: https://example.com/rules/proxy.txt
    path: ./rules/proxy-domain.yaml
    interval: 86400       # 更新间隔（秒）
```

**behavior 类型**：
- `domain`：域名列表（YAML 格式）
- `domain-text`：域名列表（文本格式，解析更高效）
- `ipcidr`：IP CIDR 列表（YAML 格式）
- `ipcidr-text`：IP CIDR 列表（文本格式）
- `classical`：不推荐

---

## 常见规则组合示例

```yaml
rules:
  # 拦截 QUIC 协议
  - SCRIPT,quic,REJECT,no-track

  # 引用规则集
  - RULE-SET,proxy-domain,Proxy
  - RULE-SET,apple-direct,DIRECT
  - RULE-SET,lan-cidr,DIRECT
  - RULE-SET,ip-cidr-text,DIRECT

  # GEOIP 匹配
  - GEOIP,CN,DIRECT

  # 兜底规则
  - MATCH,Proxy
```
