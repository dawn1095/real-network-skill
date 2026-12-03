# 覆写文件（Override）详解

## 文件格式

- 后缀：`.stoverride`
- 格式：YAML
- 优先级：高于主配置文件
- 支持同时启用多个覆写，按顺序生效

## 基本结构

```yaml
name: '自定义名称'
desc: |-
  覆写文件描述
author: '作者'
homepage: '链接'
icon: '图标 URL'
category: '分类'
date: '2024-12-10'
version: '1.0.0'

# 以下是覆写内容
http:
  mitm:
    - '*.example.com'

dns:
  nameserver:
    - https://1.0.0.1/dns-query
```

## 合并规则

### 简单类型（string、number、boolean）
直接覆盖原值：
```yaml
# 主配置
mode: rule

# 覆写
mode: global

# 结果
mode: global
```

### 字典类型
递归键值合并：
```yaml
# 主配置
dns:
  nameserver:
    - https://dns.alidns.com/dns-query

# 覆写
dns:
  nameserver-policy:
    'example.com': 114.114.114.114

# 结果
dns:
  nameserver:
    - https://dns.alidns.com/dns-query
  nameserver-policy:
    'example.com': 114.114.114.114
```

### 数组类型
覆写数组插入到原数组前面：
```yaml
# 主配置
proxies:
  - name: ss1
    type: ss

# 覆写
proxies:
  - name: new-proxy
    type: vmess

# 结果
proxies:
  - name: new-proxy
    type: vmess
  - name: ss1
    type: ss
```

### 完全覆盖（#!replace）
添加 `#!replace` 注释，完全替换原数组/字典：
```yaml
# 主配置
dns:
  nameserver:
    - https://dns.alidns.com/dns-query
    - https://doh.pub/dns-query

# 覆写
dns:
  nameserver: #!replace
    - https://1.0.0.1/dns-query

# 结果
dns:
  nameserver:
    - https://1.0.0.1/dns-query
```

## 完整合并示例

原始配置 `config.yaml`：
```yaml
dict:
  k1: true
  k2: 1
  k3:
    - 1
    - 2
    - 3
  k4:
    - 1
    - 2
    - 3
```

覆写文件：
```yaml
key: value
dict:
  k3:
    - 0
  k4: #!replace
    - 1
  k5: null
```

合并后结果：
```yaml
key: value
dict:
  k1: true
  k2: 1
  k3:
    - 0
    - 1
    - 2
    - 3
  k4:
    - 1
  k5: null
```

## 常见覆写场景

### 场景 1：修改 DNS 配置

```yaml
name: 自定义 DNS
desc: 仅使用 CloudFlare DNS

dns:
  default-nameserver: #!replace
    - system
    - 223.5.5.5
    - 1.0.0.1
  nameserver: #!replace
    - https://1.0.0.1/dns-query
    - https://[2606:4700:4700::1111]/dns-query
```

### 场景 2：添加 MitM 域名

```yaml
name: BiliBili 重定向
desc: 哔哩哔哩 CDN 自定义

http:
  force-http-engine:
    - '*.bilivideo.cn:80'
    - '*.bilivideo.com:80'
  mitm:
    - '*.bilivideo.cn:443'
    - '*.bilivideo.com:443'
  script:
    - match: ^https?:\/\/.+\.bilivideo\.com\/upgcxcode\/
      name: 'BiliBili.Redirect.request'
      type: request

script-providers:
  'BiliBili.Redirect.request':
    url: https://example.com/script.js
    interval: 86400
```

### 场景 3：修改代理节点

```yaml
name: 添加自定义节点

proxies:
  - name: my-custom-proxy
    type: vmess
    server: my-server.example.com
    port: 443
    uuid: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
    cipher: auto
    tls: true
```

### 场景 4：修改规则

```yaml
name: 自定义规则

rules:
  - DOMAIN-SUFFIX,example.com,Proxy
  - GEOIP,CN,DIRECT
  - MATCH,Proxy
```

## 最佳实践

1. **按功能拆分**：每个覆写文件专注一个功能
2. **使用 name/desc**：便于识别和管理
3. **优先使用 #!replace**：需要完全替换时使用，避免意外合并
4. **测试覆写顺序**：多个覆写时，后面的优先级更高
