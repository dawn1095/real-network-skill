# 复写（旧版语法）

官方文档：https://nsloon.app/docs/Rewrite/ （旧版页）

> **旧版文档**：本文件介绍 Loon 3.5.1 (978) 之前的 Rewrite 语法，仅用于维护旧配置，不再扩展。新配置请使用 `rewrite.md` 的新版语法；可用 https://nsloon.app/rewrite-converter 转换旧配置。

Rewrite 可以在 HTTP 请求发出前或响应返回后修改 URL、Header 和 Body，也可以直接返回重定向、拒绝响应或 Mock 数据。

**所有复写仅在 HTTP 请求或经过 MitM 解密的 HTTPS 请求中有效，并在规则匹配前执行。**

## 匹配顺序

- 本地配置中的 Rewrite 优先于插件 Rewrite
- 同一文件中按从上到下的顺序匹配
- 请求侧和响应侧 Rewrite 可以作用于同一个请求
- Loon 3.2.3 (749) 起，同侧且使用相同 URL 正则的 Rewrite 可以依次执行；前一条的输出会成为后一条的输入

## URL 替换 / 重定向

```ini
^http://www\.google\.cn header http://www.google.com
^http://example.com 302 https://example.com
^http://example.com 307 https://example.com
```

## Reject 系列

| Action | 响应 |
|---|---|
| `reject` | 直接断开连接 |
| `reject-200` | 200，空 Body |
| `reject-img` | 200，1×1 图片 |
| `reject-dict` | 200，`{}` |
| `reject-array` | 200，`[]` |

```ini
^http://example.com reject
^http://example.com reject-img
```

## 请求 Header

```ini
^http://example.com header-add Connection keep-alive
^http://example.com header-del Cookie
^http://example.com header-replace User-Agent Unknown
^http://example.com header-replace-regex User-Agent regex replace-value
```

Loon 3.2.1 (730) 起一条 Rewrite 可修改多个 Header：

```ini
^http://example.com header-add Connection keep-alive Proxy-Connection keep-alive
^http://example.com header-del Cookie Connection
^http://example.com header-replace User-Agent Unknown Content-Length 1999
```

## 响应 Header（build 729+）

```ini
^http://example.com response-header-add Connection keep-alive
^http://example.com response-header-del Cookie
^http://example.com response-header-replace Cache-Control no-cache
^http://example.com response-header-replace-regex Content-Type regex replace-value
```

同样支持一条修改多个值。

## 请求 / 响应 Body（build 729+）

```ini
# 正则替换（请求侧 request-，响应侧 response-）
^http://example.com request-body-replace-regex regex1 replace-value1 regex2 replace-value2

# JSON 增/改/删
^http://example.com response-body-json-add data.apps[0] {"appName":"loon"} data.category tool
^http://example.com response-body-json-replace data.ad {}
^http://example.com response-body-json-del data.ad

# jq 表达式
^http://example.com response-body-json-jq 'del(.data.ad)'
```

JSON Action 仅在 Body 是有效 JSON 时生效；Key Path 点分形式，数组下标 `[n]`（如 `data.apps[0].appName`）。`jq` 表达式语法见 jq 官方教程。

## Mock Body

```ini
^http://example.com mock-request-body data-type=text data=""
^http://example.com mock-request-body data-type=json data-path=request_body.json
^http://example.com mock-response-body data-type=png data-path=response_body.raw mock-data-is-base64=true status-code=200
```

| 参数 | 说明 |
|---|---|
| `data-type` | `json`、`text`、`text/event-stream`、`css`、`html`、`javascript`、`plain`、`png`、`gif`、`jpeg`、`tiff`、`svg`、`mp4`、`form-data` |
| `data` | 直接填写 Body，使用双引号 |
| `data-path` | URL 或 iCloud/Mock 目录中的文件 |
| `mock-data-is-base64` | 数据是否为 Base64 |
| `status-code` | Mock 响应状态码，仅用于响应 |

中大型数据建议使用 `data-path`。

## 注意事项

**旧语法按空格分隔参数。正则或替换内容包含空格时，请使用 `\x20`，否则配置可能解析失败。**（新版语法无此限制。）

## 旧语法配置示例

```ini
[URL Rewrite]
^http://www\.google\.cn header http://www.google.com
^http://example.com 302 https://example.com
^https?:\/\/.*\.ads\.com reject
^https?:\/\/.*\.tracking\.com reject-img
^http://example.com header-add X-Custom-Header value
^http://example.com header-del Cookie
^http://example.com response-header-add Access-Control-Allow-Origin *
^http://example.com response-body-json-del data.ad
```
