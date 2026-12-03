# 脚本 scriptings

顶层键为 `scriptings`。**5 种脚本类型**，每种以类型名作键：

```yaml
scriptings:
  - http_request:     # HTTP 请求阶段
      ...
  - http_response:    # HTTP 响应阶段
      ...
  - schedule:         # 定时任务（cron）
      ...
  - generic:          # 通用（小组件渲染、独立运行）
      ...
  - network:          # 网络事件（切换网络等）
      ...
```

## 通用字段

| 字段 | 默认 | 说明 |
|------|------|------|
| `name` | 必填 | 脚本名称 |
| `script_url` | 必填 | 脚本文件 URL（本地路径或远程链接） |
| `env` | — | 环境变量键值对，脚本中经 `ctx.env` 访问（见 `env.md`） |
| `update_interval` | 86400 | 远程脚本更新间隔（秒） |
| `timeout` | 10 | 执行超时（秒），最大 600 |
| `disabled` | false | 是否禁用 |

## 各类型专有字段

### http_request / http_response

| 字段 | 默认 | 说明 |
|------|------|------|
| `match` | 必填 | URL 匹配正则 |
| `max_size` | 1048576 (1MB) | 传递给脚本的最大 body 字节数 |
| `body_required` | false | 需读取/修改 body 时设 `true` |
| `binary_body` | false | 二进制 body（图片等）设 `true` |

```yaml
scriptings:
  - http_request:
      name: "修改请求头"
      match: "^https://api\\.example\\.com/"
      script_url: "https://example.com/scripts/modify-header.js"
      env:
        TOKEN: "my-secret-token"
      timeout: 30
      body_required: true
```

### schedule

- `cron`（必填）：cron 表达式，如 `"0 8 * * *"`（每日 8 点）。

### network

无专有必填字段，网络切换等事件时触发。

### generic

无 `match`；供小组件关联使用（见 `widgets.md`）或独立运行。

```yaml
  - schedule:
      name: "每日签到"
      cron: "0 8 * * *"
      script_url: "https://example.com/scripts/daily-checkin.js"
      env:
        USERNAME: "user123"
  - generic:
      name: "server-status"
      script_url: "https://example.com/scripts/server-status.js"
      env:
        API_URL: "https://api.example.com/status"
  - network:
      name: "网络切换通知"
      script_url: "https://example.com/scripts/network-change.js"
      timeout: 30
```

## 脚本编写

- 导出形式：`export default async function(ctx) { ... }`。
- 上下文对象 `ctx`：`ctx.env`（环境变量）、`ctx.http`（网络请求）等，完整 API 见 `javascript-api.md` 与官方 [JavaScript API 参考](https://egernapp.com/zh-CN/docs/javascript-api)。
- 处理 HTTPS 请求/响应脚本要求目标域名已被 MITM 解密（见 `mitm.md`）。

## 快速排查

1. **脚本未执行**：HTTPS 确认 MITM 已开启且域名在 hostnames；检查 `match` 正则。
2. **拿不到 body**：`body_required` 未设 `true`，或 body 超过 `max_size`。
3. **超时**：`timeout` 默认仅 10 秒，慢接口可调大（最大 600）。
4. **JS 语法错误**：查看日志定位。

## 参考来源

- https://egernapp.com/zh-CN/docs/configuration/scriptings
