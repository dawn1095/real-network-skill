# HTTP 头部重写 header_rewrites

顶层键为 `header_rewrites`。对匹配 URL 的 HTTP 请求或响应头部进行添加、替换、删除。修改 HTTPS 流量需先开启 MITM（见 `mitm.md`）。每项以操作类型作键。

## 公共字段

| 字段 | 必填 | 说明 |
|------|------|------|
| `match` | 是 | URL 匹配正则 |
| `name` | 是 | Header 名称 |
| `value` | add/replace 是 | Header 值 |
| `type` | 否 | `request`（默认）/ `response` |
| `disabled` | 否 | 是否禁用 |

## add（添加）

已存在则替换，不存在则添加：

```yaml
header_rewrites:
  - add:
      match: "^https://example\\.com"
      name: X-Custom-Header
      value: custom-value
      type: request
```

## replace（替换）

语义为替换已有头部；实际行为与 `add` 相同（存在则替换、不存在则添加）：

```yaml
  - replace:
      match: "^https://api\\.example\\.com"
      name: Cache-Control
      value: no-cache
      type: response
```

## delete（删除）

```yaml
  - delete:
      match: ".*"
      name: X-Tracking-Id
      type: request
```

## 参考来源

- https://egernapp.com/zh-CN/docs/configuration/header_rewrites
