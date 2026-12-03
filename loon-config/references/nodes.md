# 节点

官方文档：https://nsloon.app/docs/Node/ （单节点）、https://nsloon.app/docs/Node/subscription （订阅）、https://nsloon.app/docs/Node/nodefilter （筛选）

单节点写在主配置 `[Proxy]` 段，每行一个：

```ini
[Proxy]
节点名称 = 协议,服务器,端口,协议必填参数,可选参数
```

参数用英文逗号分隔；密码、路径或参数值含英文逗号时用双引号包裹。Loon 不提供节点，服务器、密码等由服务商提供。

## 通用参数（适用于支持它们的协议）

| 参数 | 说明 |
|---|---|
| `server-dns` | 解析节点服务器域名的 DNS（不替换全局 DNS），多个用英文逗号并整体加双引号。Loon 3.5.2 (996)+ |
| `ip-mode` | 节点服务器域名的 IP 栈策略：`v4-only`、`dual`、`prefer-v4`、`prefer-v6`、`v6-only` |
| `fast-open` | TCP Fast Open |
| `udp` | 是否允许转发 UDP |
| `block-quic` | 是否阻止 QUIC；需节点转发 QUIC 时设 `false` |
| `skip-cert-verify` | 跳过 TLS 证书验证 |
| `sni` | TLS 握手服务器名称 |
| `tls-profile` | TLS ClientHello 指纹：`global`、`default`、`safari-ios18`、`safari-ios-26`、`chrome`、`chrome147` |
| `tls-cert-sha256` | 服务器证书 SHA-256 指纹 |
| `tls-pubkey-sha256` | 证书公钥 SHA-256 指纹；与上一项同时配置时优先使用 |

### 节点 DNS（server-dns）

支持格式：普通 DNS（DoU，如 `223.5.5.5`、`system`、`[2001:4860:4860::8888]:53`）、DoH（`https://…/dns-query`）、DoQ（`quic://…`）、DoH3（`h3://…/dns-query`）。多个服务器并发查询取最先返回的有效结果：

```ini
server-dns="223.5.5.5,https://dns.example.com/dns-query,quic://dns.example.com"
```

节点服务器域名解析顺序：Host Map 匹配 → 节点 `server-dns` → SSID DNS → 全局 DNS；命中节点 DNS 后查询失败不再回落。即使单个服务器也建议加双引号。

## 协议格式

### Shadowsocks

```ini
SS = Shadowsocks,ss.example.com,443,aes-128-gcm,"password",obfs-name=http,obfs-host=www.example.com,fast-open=true,udp=true,udp-over-tcp=true
# ShadowTLS（与 Simple Obfs 是不同传输方式）
SS-STLS = Shadowsocks,ss.example.com,443,2022-blake3-aes-128-gcm,"base64-password",shadow-tls-password="pw",shadow-tls-sni=sni,shadow-tls-version=3,udp-port=8443
```

- 混淆参数：`obfs-name`（`none`/`http`/`tls`）、`obfs-host`、`obfs-uri`
- ShadowTLS：`shadow-tls-password`、`shadow-tls-sni`、`shadow-tls-version`（2/3）、`udp-port`；`udp-over-tcp` 走 TCP 承载 UDP
- 加密方式：`2022-blake3-aes-128-gcm`、`2022-blake3-aes-256-gcm`、`aes-128/192/256-gcm`、`chacha20-ietf-poly1305`、`xchacha20-ietf-poly1305`、`rc4`、`rc4-md5`、`aes-128/192/256-cfb`、`aes-128/192/256-ctr`、`bf-cfb`、`camellia-128/192/256-cfb`、`cast5-cfb`、`des-cfb`、`idea-cfb`、`rc2-cfb`、`seed-cfb`、`salsa20`、`chacha20`、`chacha20-ietf`

### ShadowsocksR

```ini
SSR = ShadowsocksR,ssr.example.com,443,aes-256-cfb,"password",protocol=auth_aes128_md5,protocol-param=9555:loon,obfs=tls1.2_ticket_auth,obfs-param=download.example.com
```

- 协议：`origin`、`auth_chain_a`、`auth_chain_b`、`auth_aes128_md5`、`auth_aes128_sha1`、`auth_sha1_v4`、`auth_sha1_v2`、`auth_sha1`
- 混淆：`plain`、`tls1.2_ticket_auth`、`http_simple`、`http_post`
- 加密：`none`、`rc4`、`rc4-md5-6`、`rc4-md5`、`aes-128/192/256-cfb`、`aes-128/192/256-ctr`、`bf-cfb`、`camellia-128/192/256-cfb`、`salsa20`、`chacha20`、`chacha20-ietf`
- 同样支持 ShadowTLS 参数

### HTTP / HTTPS

```ini
HTTPS = https,proxy.example.com,443,"user,name","password",sni=proxy.example.com,always-use-connect=true
HTTP-STLS = http,proxy.example.com,80,username,"password",shadow-tls-password=pw,shadow-tls-version=3
```

用户名/密码可省略，含英文逗号必须双引号。`always-use-connect=true` 始终用 HTTP CONNECT 转发；HTTP 也支持 ShadowTLS。

### SOCKS5

```ini
SOCKS5-TLS = socks5,socks.example.com,443,"user,name","password",over-tls=true,sni=socks.example.com,udp=true
SOCKS5-STLS = socks5,socks.example.com,443,username,"password",over-tls=false,shadow-tls-password=pw,shadow-tls-version=3,udp-port=8443
```

ShadowTLS 与 `over-tls=true` 不同时使用。

### VMess

```ini
VMess = VMess,vmess.example.com,443,aes-128-gcm,"uuid",transport=ws,alterId=0,path=/websocket,host=cdn.example.com,over-tls=true,sni=vmess.example.com
# Reality
VMess-Reality = VMess,vmess.example.com,443,auto,"uuid",transport=tcp,alterId=0,public-key="key",short-id=id,over-tls=true,sni=www.example.com
```

- `transport`：`tcp`、`ws`、`http`；`host`/`path` 用于 WS 或 HTTP 传输
- 加密：`none`、`auto`、`aes-128-cfb`、`aes-128-gcm`、`chacha20-ietf-poly1305`
- Reality：`public-key`、`short-id`

### VLESS

```ini
VLESS = VLESS,vless.example.com,443,"uuid",transport=ws,path=/websocket,host=cdn.example.com,over-tls=true,sni=vless.example.com
# XTLS Vision + Reality
VLESS-Reality = VLESS,vless.example.com,443,"uuid",transport=tcp,flow=xtls-rprx-vision,public-key="key",short-id=id,over-tls=true,sni=www.example.com
```

`transport`：`tcp`、`ws`、`http`；`flow` 当前支持 `xtls-rprx-vision`。支持 ShadowTLS 参数。

### Trojan

```ini
Trojan = Trojan,trojan.example.com,443,"password",transport=ws,path=/websocket,host=cdn.example.com,alpn="h2,http/1.1",sni=trojan.example.com
# Reality
Trojan-Reality = Trojan,trojan.example.com,443,"password",transport=tcp,public-key="key",short-id=id,sni=www.example.com,alpn=h2
```

`transport`：`tcp`、`ws`；兼容写法 `transport=http` 按 WebSocket 处理。旧参数 `ws=true`、`ws-path`、`ws-headers=Host:域名` 分别对应 `transport=ws`、`path`、`host`。

### WireGuard

```ini
WireGuard = WireGuard,interface-ip=192.168.2.2,interface-ipv6=2001:db8:1::2,private-key="key",mtu=1280,dns=192.168.2.1,dnsv6=2001:db8:1::1,keepalive=45,peers=[{public-key="pk",preshared-key="psk",reserved=[1,2,3],allowed-ips="0.0.0.0/0,::/0",endpoint=wg.example.com:51820}],udp=true,server-dns="223.5.5.5"
```

| 参数 | 说明 |
|---|---|
| `interface-ip` / `interface-ipv6` | 接口 IPv4 / IPv6 地址 |
| `private-key` | 本地私钥 |
| `mtu` | 默认 `1280` |
| `dns` / `dnsv6` | 隧道内使用的 DNS |
| `keepalive` | 默认 `45` 秒 |
| `peers` | Peer 数组：`public-key`、`preshared-key`、`reserved`、`allowed-ips`、`endpoint` |
| `server-dns` | 解析 endpoint 域名的 DNS（与隧道内 `dns` 含义不同），Loon 3.5.2 (996)+ |

IPv6 Endpoint 写成 `[IPv6地址]:端口`。

### Hysteria 2

```ini
Hysteria2 = Hysteria2,hy2.example.com,443,"password",sni=hy2.example.com,alpn="h3",salamander-password=obfs,server-ports="20000:20100",hop-interval=30,download-bandwidth=100
```

`download-bandwidth` 单位 Mbps；`server-ports` 端口跳跃范围，`hop-interval` 切换间隔秒数。

### AnyTLS

```ini
AnyTLS = AnyTLS,anytls.example.com,443,"password",sni=anytls.example.com,public-key="key",short-id=id,idle-session-timeout=30,max-stream-count=8
```

`idle-session-timeout` 空闲会话超时秒数；`max-stream-count` 单会话并发 Stream 数；`public-key`/`short-id` 用于 Reality。

### Custom by JavaScript

```ini
Custom = Custom,custom.example.com,443,aes-128-gcm,"password",script-path=https://example.com/custom-proxy.js,sni=custom.example.com
```

`script-path` 可为本地文件名或远程 URL；协议是否用加密/密码/TLS 由脚本实现决定（示例见 LoonExampleConfig 仓库 `Script/http.js`）。

## TLS 证书指纹

`skip-cert-verify=false` 时校验信任链、有效期和主机名；自签名证书建议安装信任或配置指纹：

```bash
openssl x509 -noout -fingerprint -sha256 -inform pem -in your-cert.pem
# 公钥指纹
openssl x509 -pubkey -noout -in your-cert.pem > server_pubkey.pem
openssl pkey -pubin -in server_pubkey.pem -outform DER | openssl dgst -sha256
```

---

# 订阅节点

官方文档：https://nsloon.app/docs/Node/subscription

订阅写在 `[Remote Proxy]` 段：

```ini
[Remote Proxy]
机场订阅 = https://example.com/subscription,parser-enabled=true,udp=default,block-quic=default,fast-open=default,vmess-aead=true,skip-cert-verify=default,flexible-sni=false,enabled=true,img-url=https://example.com/icon.png,parser-plugin=订阅解析器,argument="key=value",server-dns="223.5.5.5"
```

| 参数 | 说明 |
|---|---|
| `parser-enabled` | 是否使用资源解析器（兼容 `parser-enable`） |
| `udp` / `block-quic` / `fast-open` / `skip-cert-verify` | 覆盖订阅内节点对应设置：`true`/`false`/`default` |
| `vmess-aead` | 是否要求 VMess AEAD：`true`/`false`/`default` |
| `flexible-sni` | 节点未指定 SNI 且服务器为 IP、传输层配置了 Host 时，是否用 Host 作 SNI |
| `enabled` | 是否启用此订阅 |
| `img-url` | 订阅图标 |
| `parser-plugin` | 解析订阅的插件名称、标签或 URL |
| `argument` | 传给资源解析器的参数（兼容 `arguments`） |
| `server-dns` | 订阅内所有节点解析服务器域名的 DNS，整体加双引号，Loon 3.5.2 (996)+ |

`default` 表示保留节点自身设置。

## 订阅响应内容

支持：UTF-8 文本、整体 Base64、Loon 标准节点每行一个、`ss://`/`ssr://`/`vmess://`/`vless://`/`trojan://`/`hysteria2://`/`hy2://`/`anytls://` URI 每行一个、带 Section 的订阅文件。空行与 `#` 注释行忽略。

## Section 格式（新订阅建议）

```ini
[DNS]
dns-server = system,223.5.5.5
doh-server = https://dns.alidns.com/dns-query
doq-server = quic://dns.adguard-dns.com
doh3-server = h3://dns.example.com/dns-query

[Host]
hk-node.example.com = 192.0.2.10          # 域名到 IP
sg-node.example.com = edge-node.example.com  # 域名别名
*.jp-node.example.com = server:https://dns.alidns.com/dns-query  # 指定 DNS
dual-node.example.com = ip-mode:prefer-v4 # 指定 IP 栈
ssid:Office-WiFi = server:system          # SSID 指定 DNS
198.51.100.10 = 192.0.2.20                # IP 到 IP
proxy-origin.example.com = 192.0.2.30,use-in-proxy=true  # 代理内继续使用映射

[Proxy]
HK-SS = Shadowsocks,hk-node.example.com,443,aes-128-gcm,"password",udp=true
```

`[Host]` 支持 `*`、`?` 通配域名，加载后合并进当前 Host Map 并优先于主配置。节点行可单独加 `server-dns`。

**订阅节点服务器域名解析顺序**：订阅 `[Host]` 固定配置 → 主配置 Host Map → 订阅项 `server-dns` → 节点行 `server-dns` → 订阅 `[DNS]` → SSID/全局 DNS；命中指定 DNS 后失败不回落。

## 流量与到期时间

服务端通过 `Subscription-Userinfo` Header 下发（字段名不区分大小写，分号分隔）：

```http
Subscription-Userinfo: upload=1073741824; download=2147483648; total=107374182400; expire=1798761600
```

`upload`/`download`/`total` 单位字节；`expire` 为 Unix 时间戳秒。已用流量 = `upload + download`。

---

# 节点筛选

官方文档：https://nsloon.app/docs/Node/nodefilter

从本地节点和订阅节点中快速建立分类，配置在 `[Remote Filter]` 模块，或 App 内：配置页面 → 筛选节点 → 右上角添加（默认筛选全部节点）。

- `NodeSelect`：手动选择节点
- `NameKeyword`：按节点名称关键词筛选
- `NameRegex`：正则筛选节点名称

常用正则：

```text
^.*(A|B)      包含 A 或 B
(A.*B|B.*A)  同时包含 A 和 B
^(?!.*A)     不包含 A
^(?!.*?B).*A 包含 A，但不包含 B
```
