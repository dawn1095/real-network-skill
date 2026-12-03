# 规则

官方文档：https://lowertop.github.io/Shadowrocket/#添加规则

规则决定哪些网络请求走代理、哪些直连。

## 规则优先级

规则从上到下逐条匹配，匹配到即停止：
- 模块中的规则优先于配置文件
- 上面的规则优先于下面的规则
- 域名类规则优先于 IP 类规则
- 自动编译遵循：显式优先 → 推断其次 → FINAL 兜底

## 规则类型

### 域名类
| 类型 | 说明 | 示例 |
|------|------|------|
| DOMAIN-SUFFIX | 匹配域名后缀 | `DOMAIN-SUFFIX,example.com,DIRECT` |
| DOMAIN-KEYWORD | 匹配域名关键词 | `DOMAIN-KEYWORD,exa,DIRECT` |
| DOMAIN-WILDCARD | 通配符匹配（*、?） | `DOMAIN-WILDCARD,a*c.example*.com,DIRECT` |
| DOMAIN | 匹配完整域名 | `DOMAIN,www.example.com,DIRECT` |

### IP 类
| 类型 | 说明 | 示例 |
|------|------|------|
| IP-CIDR | 匹配 IPv4/IPv6 地址段 | `IP-CIDR,192.168.1.0/24,DIRECT` |
| IP-ASN | 匹配 ASN 编号 | `IP-ASN,56040,DIRECT` |
| GEOIP | 匹配 IP 数据库 | `GEOIP,CN,DIRECT` |

IP 类规则加 `no-resolve` 可跳过 DNS 查询：
```
IP-CIDR,172.16.0.0/12,DIRECT,no-resolve
```

### HTTP 类
| 类型 | 说明 | 示例 |
|------|------|------|
| USER-AGENT | 匹配 UA（支持 *） | `USER-AGENT,MicroMessenger*,DIRECT` |
| URL-REGEX | 匹配 URL 正则 | `URL-REGEX,^https?://.+/item.+,REJECT` |

### 端口类
| 类型 | 说明 | 示例 |
|------|------|------|
| DST-PORT | 匹配目标端口 | `DST-PORT,443,DIRECT` |

### 规则集类
| 类型 | 说明 |
|------|------|
| RULE-SET | 匹配规则集内容（需包含规则类型） |
| DOMAIN-SET | 匹配域名集内容（不包含规则类型） |
| SCRIPT | 匹配脚本名称 |

### 逻辑规则
| 类型 | 说明 | 示例 |
|------|------|------|
| AND | 与规则 | `AND,((DOMAIN,www.example.com),(DST-PORT,123)),DIRECT` |
| OR | 或规则 | `OR,((DST-PORT,123),(DST-PORT,456)),DIRECT` |
| NOT | 非规则 | `NOT,((DST-PORT,123)),DIRECT` |
| PROTOCOL | 匹配传输协议（仅子规则） | `AND,((PROTOCOL,UDP),(DST-PORT,443)),REJECT-NO-DROP` |

### 兜底规则
```
FINAL,PROXY
```

## 规则策略

| 策略 | 说明 |
|------|------|
| PROXY | 代理转发 |
| DIRECT | 直连 |
| TAILSCALE | Tailscale 出口 |
| REJECT | 拒绝（404） |
| REJECT-DICT | 返回空 JSON 对象 |
| REJECT-ARRAY | 返回空 JSON 数组 |
| REJECT-200 | 返回 200 无内容 |
| REJECT-IMG | 返回 1px GIF |
| REJECT-TINYGIF | 返回 1px GIF |
| REJECT-DROP | 丢弃 IP 包 |
| REJECT-NO-DROP | 返回 ICMP 端口不可达 |

还可选择分组、代理分组、订阅、服务器节点等。

### 策略扩展参数
- **Extended Matching**：同时匹配 SNI 和 HTTP 主机标头（默认开启）
- **Pre Matching**：预匹配，最高优先级拒绝请求

纯文本示例：
```
[Rule]
DOMAIN,ad.com,REJECT,extended-matching,pre-matching
```

## APP 分流

iOS 通过域名/IP/UA 规则实现 APP 分流。

示例：YouTube 走代理
```
[Rule]
RULE-SET,https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Shadowrocket/YouTube/YouTube.list,PROXY
```

如果引用域名集，规则类型选择 `DOMAIN-SET`。

## 规则集 URL
查看当前使用的远程规则资源，✅ 表示成功，❎ 表示失败。

## 脚本 URL
查看当前使用的远程脚本资源。
