# 代理协议完整参考

## 通用参数

所有代理节点必须包含：
- `name`：代理名称（唯一）
- `type`：代理类型

大多数代理还需要：
- `server`：服务器地址（域名或 IP）
- `port`：端口

可选通用参数：
- `tls`：是否基于 TLS
- `skip-cert-verify`：忽略证书验证
- `server-cert-fingerprint`：证书 SHA256 指纹（Hex）
- `sni`：Server Name Indication（默认为 server）
- `alpn`：ALPN 数组
- `interface-name`：绑定网卡（仅 macOS）
- `benchmark-url`：延迟测试 URL（默认 http://www.apple.com/）
- `benchmark-timeout`：延迟测试超时（默认 5 秒）
- `benchmark-disabled`：禁用延迟测试

QUIC 协议端口跳跃：
- `ports`：端口/范围，逗号分隔
- `hop-interval`：跳跃间隔（默认 30 秒）

UDP DNS 服务器：
- `udp-nameserver`：UDP DNS 数组

---

## Shadowsocks / Shadowsocks2022

```yaml
- name: ss1
  type: ss
  server: server
  port: 443
  cipher: chacha20-ietf-poly1305
  password: 'password'
  udp: true
  plugin: null
  plugin-opts:
    mode:
    host:
```

**加密方式**：aes-128-gcm, aes-192-gcm, aes-256-gcm, aes-128-cfb, aes-192-cfb, aes-256-cfb, aes-128-ctr, aes-192-ctr, aes-256-ctr, rc4-md5, chacha20, chacha20-ietf, xchacha20, chacha20-ietf-poly1305, xchacha20-ietf-poly1305, 2022-blake3-aes-128-gcm, 2022-blake3-aes-256-gcm

### 插件

**obfs**（simple-obfs）：
```yaml
plugin: obfs
plugin-opts:
  mode: tls  # 或 http
  host: bing.com
```

**v2ray-plugin**（WebSocket）：
```yaml
plugin: v2ray-plugin
plugin-opts:
  mode: websocket
  tls: true
  skip-cert-verify: true
  host: bing.com
  path: '/'
  headers:
    custom: value
```

**shadow-tls**（v2/v3）：
```yaml
plugin: shadow-tls
plugin-opts:
  password: signalingsong
  host: weather-data.apple.com
  skip-cert-verify: false
  version: 3
```

---

## ShadowsocksR

```yaml
- name: ssr
  type: ssr
  server: server
  port: 443
  cipher: chacha20-ietf
  password: 'password'
  obfs: tls1.2_ticket_auth
  protocol: auth_sha1_v4
  obfs-param: domain.tld
  protocol-param: '#'
```

混淆：plain, http_simple, http_post, random_head, tls1.2_ticket_auth, tls1.2_ticket_fastauth

协议：origin, auth_sha1_v4, auth_aes128_md5, auth_aes128_sha1, auth_chain_a, auth_chain_b

---

## VMess

```yaml
- name: vmess
  type: vmess
  server: server
  port: 443
  uuid: d0529668-8835-11ec-a8a3-0242ac120002
  alterId: 64
  cipher: auto
  network: ws
  tls: true
  skip-cert-verify: true
  servername: example.com
  ws-opts:
    path: /path
    headers:
      Host: v2ray.com
    max-early-data: 2048
    early-data-header-name: Sec-WebSocket-Protocol
```

cipher：auto, aes-128-gcm, chacha20-poly1305, none

network：ws, h2, http, grpc

h2 配置：
```yaml
network: h2
tls: true
h2-opts:
  host:
    - http.example.com
    - http-alt.example.com
  path: /
```

---

## VLESS

```yaml
- name: vless
  type: vless
  server: server
  port: 443
  uuid: d0529668-8835-11ec-a8a3-0242ac120002
  flow: xtls-rprx-direct
  skip-cert-verify: true
  network: h2
  tls: true
  client-fingerprint: chrome
  ws-opts:
    path: /path
    headers:
      Host: v2ray.com
  grpc-opts:
    grpc-service-name: 'example'
  h2-opts:
    host:
      - http.example.com
    path: /
  reality-opts:
    public-key:
    short-id:
```

flow：xtls-rprx-origin, xtls-rprx-direct, xtls-rprx-splice, xtls-rprx-vision

---

## Trojan

```yaml
- name: trojan
  type: trojan
  server: server
  port: 443
  password: yourpassword
  udp: true
  sni: example.com
  alpn:
    - h2
    - http/1.1
  skip-cert-verify: true
  network: ws
  grpc-opts:
    grpc-service-name: 'example'
```

---

## Snell

```yaml
- name: snell
  type: snell
  server: server
  port: 44046
  psk: yourpsk
  version: 3
  udp: true
  obfs-opts:
    mode: http  # 或 tls
    host: bing.com
```

UDP 需要 v3+ 服务端。

---

## Hysteria

```yaml
- name: hysteria
  type: hysteria
  server: server
  port: 443
  up-speed: 100    # Mbps
  down-speed: 100  # Mbps
  auth-str: your-password
  protocol: ''     # udp / wechat-video
  obfs: ''
  sni: example.com
  alpn:
    - hysteria
  skip-cert-verify: true
```

---

## Hysteria2

```yaml
- name: hysteria2
  type: hysteria2
  server: server
  port: 443
  auth: your-password
  fast-open: true
  obfs: salamander
  obfs-password: your-obfs-password
  sni: example.com
  skip-cert-verify: true
  up-speed: 100
  down-speed: 100
```

启用 salamander 需同时配置 `obfs: salamander` 和 `obfs-password`。

---

## TUIC

```yaml
# v5
- name: tuic-v5
  type: tuic
  server: server
  port: 443
  version: 5
  uuid: d0529668-8835-11ec-a8a3-0242ac120002
  password: your_password
  skip-cert-verify: true
  sni: ''
  alpn:
    - h3

# v4
- name: tuic-v4
  type: tuic
  server: server
  port: 443
  version: 4
  token: 'your_token'
  skip-cert-verify: true
  sni: ''
  alpn:
    - h3
```

默认 ALPN 为 h3，服务端需加 `--alpn h3`。

---

## Juicity

```yaml
- name: juicity
  type: juicity
  server: server
  port: 443
  uuid: d0529668-8835-11ec-a8a3-0242ac120002
  password: your_password
  skip-cert-verify: true
  sni: ''
  alpn:
    - h3
```

---

## SOCKS5

```yaml
- name: socks
  type: socks5
  server: server
  port: 443
  username: username
  password: password
  tls: true
  skip-cert-verify: true
  udp: true
```

---

## HTTP

```yaml
- name: http
  type: http
  server: server
  port: 443
  headers:
    key: value
  tls: true          # https
  skip-cert-verify: true
  username: username
  password: password
```

---

## WireGuard

```yaml
- name: wireguard
  type: wireguard
  server: server
  port: 51820
  ip: 10.8.4.8
  # ipv6: fe80::e6bf:faff:fea0:9fae
  private-key: 0G6TTWwvgv8Gy5013/jv2GttkCLYYaNTArHV0NdNkGI=
  public-key: 0ag+C+rINHBnvLJLUyJeYkMWvIAkBjQPPObicuBUn1U=
  # preshared-key:
  dns: [1.0.0.1, 223.6.6.6]
  # mtu: 1420
  # reserved: [0, 0, 0]
  # keepalive: 45
```

---

## Tailscale

```yaml
# 方式一：auth-key 自动接入
- name: ts-main
  type: tailscale
  auth-key: tskey-auth-xxxxxxxxxxxxxxxx
  hostname: ts-main
  control-url: https://controlplane.tailscale.com
  ephemeral: false
  exit-node: exit-gateway.example.ts.net

# 方式二：交互认证（省略 auth-key）
- name: ts-interactive
  type: tailscale
  hostname: ts-interactive
  control-url: https://controlplane.tailscale.com
  ephemeral: false
  exit-node: exit-gateway.example.ts.net
```

---

## SSH

```yaml
- name: ssh
  type: ssh
  server: server
  port: 22
  user: root
  password: password
  private-key: |
    -----BEGIN RSA PRIVATE KEY-----
    ...
    -----END RSA PRIVATE KEY-----
  private-key-passphrase: your-passphrase
```

不支持 UDP 转发。

---

## AnyTLS

```yaml
- name: anytls
  type: anytls
  server: server
  port: 443
  password: yourpassword
```

---

## TrustTunnel

```yaml
- name: trusttunnel
  type: trusttunnel
  server: server
  port: 443
  username: user
  password: pass
  # quic: true       # HTTP/3 over QUIC
  # sni: example.com
  # alpn:
  #   - h2
  # skip-cert-verify: true
  # server-cert-fingerprint: abcd...
```

默认 HTTP/2 over TLS，`quic: true` 切换 HTTP/3 over QUIC。

---

## Direct（指定网卡）

```yaml
- name: my-corp-vpn
  type: direct
  interface-name: utun3
```

用于强制流量通过指定网卡，解决 VPN 共存问题。
