# HTTP 消息体重写 body_rewrites

顶层键为 `body_rewrites`。修改匹配 URL 的 HTTP 请求/响应消息体，支持**正则替换**与 **jq 过滤器**两种方式，均以作用阶段作键（`request_*` / `response_*`）。修改 HTTPS 流量需先开启 MITM（见 `mitm.md`）。

## 正则替换（request_regex / response_regex）

| 字段 | 必填 | 说明 |
|------|------|------|
| `match` | 是 | URL 匹配正则 |
| `find` | 是 | body 内查找的正则，支持捕获组 |
| `replace` | 是 | 替换内容，支持 `$1`/`$2` 引用捕获组 |
| `disabled` | 否 | 是否禁用 |

```yaml
body_rewrites:
  - response_regex:
      match: "^https://api\\.example\\.com/data"
      find: '"status":\s*"pending"'
      replace: '"status": "completed"'
  - request_regex:
      match: "^https://api\\.example\\.com/submit"
      find: '"version":\s*"1.0"'
      replace: '"version": "2.0"'
```

## jq 过滤器（request_jq / response_jq）

处理 JSON body 的结构化修改：

| 字段 | 必填 | 说明 |
|------|------|------|
| `match` | 是 | URL 匹配正则 |
| `filter` | 是 | jq 表达式（如 `.data.field = "value"`、`del(.unwanted)`） |
| `disabled` | 否 | 是否禁用 |

```yaml
body_rewrites:
  - request_jq:
      match: "^https://api\\.example\\.com/submit"
      filter: '.data.timestamp = now | .data.version = "2.0"'
  - response_jq:
      match: "^https://api\\.example\\.com/config"
      filter: '.settings.theme = "dark"'
```

## 选型建议

- 简单文本替换 / 非 JSON 内容：`*_regex`。
- JSON 结构化修改（增删字段、改嵌套值）：`*_jq`，避免正则脆弱匹配。
- 需要条件逻辑或远程数据参与改写：用脚本（`scripts.md`）。

## 参考来源

- https://egernapp.com/zh-CN/docs/configuration/body_rewrites
