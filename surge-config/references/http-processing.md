# HTTP 处理 [URL Rewrite] / [Header Rewrite] / [Body Rewrite] / [MITM] / [Map Local]

Surge 可以抓取、修改 HTTP/HTTPS 流量。**处理 HTTPS 流量必须以开启 [MITM] 为前提**。

## MITM（HTTPS 解密）

```ini
[MITM]
enable = true
hostname = *.example.com, *.apple.com
ca-p12 = MII...
ca-passphrase = secret
```

- `enable`、`hostname`（要解密的域名匹配）、`ca-p12`（CA 证书）、`ca-passphrase`、`skip-hostnames`。
- 开启后 Surge 替换 CA 证书，需在设备上安装并信任该 CA。
- 抓包、URL/Header/Body 重写、HTTP 请求/响应脚本都依赖 MITM。
- 可用 `auto-quic-block`（阻断 QUIC 从而强制走解密）、`h2` 等参数。

> **提醒**：解密 HTTPS 需信任 Surge 根证书，改动 ca 会影响已信任的证书，谨慎操作。

## [URL Rewrite]

把匹配的 URL 改写（302 跳转头部重写 / 直接拒绝 / 自定义响应），仅存在于 MITM 或 HTTP 流量中：

```ini
[URL Rewrite]
^https://example\.com/old(.*) https://example.com/new$1 header
```

- 每行 `正则 替换内容 参数`。
- 参数常用 `header`（302 重定向头）、`reject`（拒绝请求）等。

## [Header Rewrite]

修改请求/响应头：

```
[Header Rewrite]
^https://example\.com/request$ X-Custom-Header value
```

- 支持精确 URL / 正则定位，请求头与响应头分开用法。

## [Body Rewrite]

修改请求/响应**正文**，支持 JQ 规则改写 JSON：

```ini
[Body Rewrite]
^https://api\.example\.com/data$ response-body "regex" = "replacement" 502
```

- 可用正则替换或 JQ 脚本（`response-body`/`request-body`）。
- 常见于 Mock 数据、修改接口返回。

## [Map Local]（Mock / 本地响应）

将请求映射到一个本地响应，常用于测试与开发：

```ini
[Map Local]
^https://example\.com/ GET file:///path/to/response.json
```

- 直接返回本地文件内容，不访问真实服务器。

## 快速排查

1. 重写/脚本对 **HTTPS 不生效** → 检查 [MITM] 是否开启、域名是否在 `hostname`、证书是否信任。
2. 正则不匹配 → 用在线正则或先对 http 流量验证。
3. Header/Body 改写需对应请求/响应，区分关键字。
4. QUIC/HTTP3 会绕过解密 → 配置 `auto-quic-block` 或 `block-quic`。

## 相关文件

- HTTPS 解密前提：参考 `profile.md`
- 流量中运行脚本：`scripting.md`

## 参考来源

- https://manual.nssurge.com/http-processing/...（概述及各处理）
- https://manual.nssurge.com/http-processing/mitm.html（MITM）
- https://surge.mitsea.com/（中文手册）