# 脚本 [Script]

Surge 内置 JavaScript 运行时（JavaScriptCore），可在多个阶段执行脚本，实现动态修改、定时任务等。

## 脚本类型

| 类型 | 触发时机 | 用途 |
|------|---------|------|
| `http-request` | 请求发出前 | 修改请求头/体 |
| `http-response` | 响应到达后 | 修改响应体/头 |
| `cron` | 按 cron 定时 | 定时任务、通知 |
| `event` | 系统事件 | `network-changed` 等 |
| `rule` | 规则匹配阶段 | 动态判定策略 |
| `dns` | DNS 查询阶段 | 改解析结果 |

```ini
[Script]
http-response ^https://api\.example\.com/data$ requires-body = true, script-path = script.js, timeout = 10
cron "0 9 * * *" script-path = daily.js
```

## 脚本 API（全局对象）

- `$httpClient` `.get/.post/...`：发起 HTTP 请求。
- `$notification.post(title, subtitle, body)`：发送系统通知。
- `$persistentStore.write/read/remove`：持久化存储 kv。
- `$utils.log`、`$utils.base64Encode/Decode` 等工具。
- `$environment`：运行环境信息。
- `$request` / `$response` / `$done()`：请求阶段取参并完成。
- 二进制体需按 `binary-body-mode` 处理。

## HTTP 请求 / 响应脚本

```js
// response 脚本
let body = $response.body;
body = body.replace('foo', 'bar');
$done({ body });
```

- 处理 HTTPS 需要 [MITM]。
- `requires-body` 用于需要读取正文的 http-response 脚本。

## Cron / 事件脚本

```js
// cron 定时任务
$httpClient.get('https://api.example.com', function(err, resp, data){
  $notification.post('标题', '副标题', data);
});
```

- cron 表达式写法与常见规则一致（秒 分 时 日 月 周）。

## 规则脚本（rule）

```ini
rule script-path = rule.js
```

- 在 `rule.js` 中用 `$done(policyName)` 或 `$done({type:'xx'})` 返回建议策略，实现动态分流。

## DNS 脚本

用于对 DNS 结果进行自定义处理（改 IP、过滤等），返回给 Surge。

## 相关文件

- MITM 前提：`http-processing.md`
- 运行环境参数：`others.md`

## 参考来源

- https://manual.nssurge.com/scripting/...（各脚本类型与 API）
- https://manual.nssurge.com/scripting/common.html（$httpClient 等公共 API）