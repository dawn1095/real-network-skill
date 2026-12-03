# DNS 配置

官方文档：https://lowertop.github.io/Shadowrocket/#修改dns

## DNS 覆写

点击配置文件 ⓘ > 通用 > DNS 覆写

DNS 覆写仅针对直连类域名，代理类域名经由代理服务器解析。并行查询，使用最快返回结果。

### 普通 DNS
```
dns-server = 223.5.5.5,119.29.29.29
```

### DNS-over-HTTPS（DoH）
```
dns-server = https://dns.alidns.com/dns-query
```

### DNS-over-HTTP/3（DoH3）
```
dns-server = h3://dns.alidns.com/dns-query
```

### DNS-over-QUIC（DoQ）
```
dns-server = quic://223.5.5.5
```

### DNS-over-TLS（DoT）
```
dns-server = tls://223.5.5.5
```

## 备用 DNS

查询失败或超过 2 秒时回退。`system` 或留空表示回退系统 DNS。

---

## DNS-over-PROXY

通过代理转发 DNS 查询请求。

### 使用默认节点转发
```
dns-server=https://dns.google/dns-query#proxy
dns-server=https://dns.google/dns-query#proxy=proxy
```

### 使用指定节点转发
节点名称需 URL 编码（如 `香港 01` → `%E9%A6%99%E6%B8%AF%2001`）：
```
dns-server=https://dns.google/dns-query#proxy=%E9%A6%99%E6%B8%AF%2001
```

### ECS 参数
设置 EDNS Client Subnet，向 DNS 服务器传递客户端子网信息：
```
dns-server=https://dns.google/dns-query#ecs=120.76.0.0/14|2620:149:af0::10/56&ecs-override=true
```

### ecs-override
强制使用 ecs 指定的子网范围：
```
dns-server=https://dns.google/dns-query#proxy=name&ecs=1.1.0.0/14|2620:149:af0::10/56&ecs-override=true
```

## no-resolve 的作用

当域名请求遇到 IP 类规则时，Shadowrocket 会向本地 DNS 查询。加 `no-resolve` 跳过此规则，不触发 DNS 查询：
```
IP-CIDR,172.16.0.0/12,DIRECT,no-resolve
```
