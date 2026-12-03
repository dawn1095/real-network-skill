# 规则 rules

`rules` 控制流量走向，按**配置顺序依次匹配，首个命中即生效**。**每条规则是结构化对象**（类型作键 + `match`/`policy` 字段），不是 Clash 风格的逗号行：

```yaml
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

- `policy`：代理节点名 / 策略组名 / 内置策略（`DIRECT` 直连、`REJECT` 拒绝，可用于去广告）。

## 规则类型

### 域名类

| 类型 | 键 | 说明 |
|------|-----|------|
| 精确 | `domain` | 完整域名匹配 |
| 关键词 | `domain_keyword` | 子串包含 |
| 后缀 | `domain_suffix` | 后缀及子域 |
| 正则 | `domain_regex` | 正则表达式 |
| 通配 | `domain_wildcard` | glob 通配（如 `*.google.*`） |

### IP / 网络类

| 类型 | 键 | 说明 |
|------|-----|------|
| 归属地 | `geoip` | 国家/地区码（如 `CN`） |
| IPv4 网段 | `ip_cidr` | CIDR（如 `192.168.0.0/16`） |
| IPv6 网段 | `ip_cidr6` | CIDR（如 `"2001:db8::/32"`） |
| 自治域 | `asn` | 如 `"AS13335"` |

IP 类规则（`geoip`/`ip_cidr`/`ip_cidr6`/`asn`）默认会触发 DNS 解析；加 `no_resolve: true` 只匹配已解析过的 IP 且不触发额外查询，避免 DNS 泄漏。

### 其他单条件

| 类型 | 键 | 说明 |
|------|-----|------|
| URL 正则 | `url_regex` | 完整 URL 正则 |
| UA | `user_agent` | 如 `"*Chrome*"` |
| 目标端口 | `dest_port` | `"80,443,8000-9000"` |
| 协议 | `protocol` | `udp` / `tcp` 等 |
| Wi-Fi | `ssid` | SSID 通配（如 `Home*`） |

### 规则集 rule_set

引用远程规则集文件，可复用去广告/分流大列表：

```yaml
- rule_set:
    match: "https://example.com/rules.yaml"
    policy: Select
    update_interval: 86400
```

### 逻辑组合 and / or / not

`match` 为子规则数组（`not` 为单个子规则）：

```yaml
- and:
    match:
      - domain_suffix:
          match: "example.com"
      - dest_port:
          match: "443"
    policy: Proxy
- or:
    match:
      - domain_keyword:
          match: "google"
      - domain_keyword:
          match: "youtube"
    policy: Proxy
- not:
    match:
      geoip:
        match: CN
    policy: Proxy
```

### 兜底 default

`default` 定义未命中其它规则时的默认策略，**应写在规则列表最后**（Egern 没有 `FINAL` 关键字）：

```yaml
- default:
    policy: Select
```

## 实战要点

1. **顺序即优先级**：常命中、判定成本低的域名规则放前面；IP 规则放后、`default` 兜底。
2. **`no_resolve`**：IP 类规则避免触发 DNS 解析。
3. **去广告**：命中广告域名/规则的流量指向 `REJECT`。
4. **类型为小写下划线风格**（`domain_suffix` 而非 `DOMAIN-SUFFIX`）。

## 参考来源

- https://egernapp.com/zh-CN/docs/configuration/rules
