# URL 重写 url_rewrites 与 Map Local

`url_rewrites` 与 `map_locals` 均为顶层键。URL 重写按正则匹配 URL 并改写请求；Map Local 将匹配请求直接映射为本地自定义响应。

## url_rewrites

字段：`match`（URL 正则，必填）、`location`（目标地址，支持 `$1` 捕获组引用）、`status_code`（可选：`301`/`302`/`307` 等；**省略时为透明转发模式**，客户端无感知）。

```yaml
url_rewrites:
  # 重定向模式：307 跳转
  - match: "(.*google)\\.cn"
    location: $1.com
    status_code: 307
  # 301 永久重定向
  - match: "^https://old\\.example\\.com/(.*)$"
    location: "https://new.example.com/$1"
    status_code: 301
  # 透明转发：客户端无感知
  - match: "^https://api\\.example\\.com/v1/(.*)$"
    location: "https://api.example.com/v2/$1"
  # Reject 模式：拦截广告请求，返回空 JSON
  - match: "^https://ads\\.example\\.com"
    location: "http://reject-dict/"
```

## map_locals

将匹配的 URL 直接返回本地自定义响应，不访问真实服务器。字段：`match`（必填）、`status_code`、`headers`、`body`。

```yaml
map_locals:
  - match: "^https://api\\.example\\.com/mock$"
    status_code: 200
    headers:
      Content-Type: application/json
    body: '{"code": 0, "message": "ok"}'
```

## 使用要点

1. 修改 HTTPS 流量需先开启 MITM（见 `mitm.md`）。
2. `status_code` 有无决定"重定向"还是"透明转发"，按需选择。
3. 拦截类需求（广告占位、Mock）优先 `map_locals` 或 `http://reject-dict/`。
4. 复杂动态修改改用脚本（见 `scripts.md`）。

## 参考来源

- https://egernapp.com/zh-CN/docs/configuration/url_rewrites
- https://egernapp.com/zh-CN/docs/configuration/example（map_locals 示例）
