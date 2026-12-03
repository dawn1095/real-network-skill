# DNS 与 Host 映射

官方文档：https://nsloon.app/docs/DNS/ 、https://nsloon.app/docs/DNS/hostmap

## DNS 查询方式

Loon 支持四种 DNS 查询方式，配置在 `[General]`：

```ini
[General]
# 普通 DNS（标准 UDP）；system 表示系统 DNS，多个用英文逗号分隔
dns-server = system,119.29.29.29,223.5.5.5
# DNS over HTTPS（DoH）
doh-server = https://example.com/dns-query
# DNS over QUIC（DoQ），默认端口 853
doq-server = quic://example.com:784
# DNS over HTTP/3（DoH3）
doh3-server = h3://example.com/dns-query
```

## 查询逻辑

- 普通 DNS 与加密 DNS（DoH/DoQ/DoH3）同时配置时，**优先使用加密 DNS**
- 并发查询所有有效服务器，采用最先返回的结果
- 加密 DNS 查询失败时默认回落到普通 DNS（可在 App 的 DNS 服务器页面关闭）

## 缓存

LRU 内存缓存：查询前先查缓存，有效直接使用；TTL 过期重新查询；无缓存时并发查询。缓存仅在 Loon 运行期间有效，关闭后清除。

---

## DNS 映射（Host Map）

配置在主配置 `[Host]` 段，用于为指定域名或 SSID 设置固定 IP、别名或 DNS 服务器：

```ini
[Host]
example.com = 192.168.1.20        # 域名映射到固定 IP
example.com = example.com.cn      # 域名映射到另一个域名（别名）
*.testflight.apple.com = server:8.8.4.4   # 为域名指定 DNS 服务器
*.apple.com = server:system       # system 表示系统 DNS
ssid:LOON's WIFI = server:system  # 为特定 SSID 指定 DNS
ssid:LOON WIFI = server:https://example.com/dns-query
example.com = ip-mode:ipv4-only   # 为域名指定 IP 模式
198.51.100.10 = 192.0.2.20        # IP 到 IP 映射
example.com = 192.0.2.10,use-in-proxy=true   # 代理内继续使用映射
```

- 域名键支持 `*` 和 `?` 通配符
- `ip-mode` 可选值与语义见 `general.md`：`ipv4-only`、`dual`、`ipv4-preferred`、`ipv6-preferred`

## DNS 配置示例

```ini
[General]
dns-server = system,119.29.29.29,223.5.5.5
doh-server = https://dns.alidns.com/dns-query,https://doh.pub/dns-query
doq-server = quic://dns.adguard-dns.com
doh3-server = h3://223.6.6.6/dns-query
ip-mode = dual
real-ip = *.apple.com,*.icloud.com
hijack-dns = *:53,8.8.8.8
```
