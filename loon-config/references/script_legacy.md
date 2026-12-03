# 脚本（旧版语法）

官方文档：https://nsloon.app/docs/Script/ （旧版页）

> **旧版文档**：本文件介绍 Loon 3.5.1 (982) 及之前的 Script 配置语法，仅用于维护现有配置。新配置请使用 `script.md` 的新版语法；可用 https://nsloon.app/script-converter 迁移旧配置。脚本运行时 API 见 `script_api.md`。

## http-request

在请求发出前执行：

```ini
http-request ^https?:\/\/example\.com script-path=request.js,tag=请求脚本,requires-body=true,binary-body-mode=false,timeout=10,argument="name=loon",enable=true
```

| 参数 | 说明 |
|---|---|
| `requires-body` | 是否读取请求 Body |
| `binary-body-mode` | 是否以 `Uint8Array` 读取 Body |
| `argument` | 传给脚本的参数，建议双引号 |
| `timeout` | 超时时间，默认 10 秒 |

可用对象：`$request.url`、`$request.method`、`$request.headers`、`$request.body`（需 `requires-body=true`）、`$request.h2_trailers`（Build 927+）。

结束脚本方式：

```javascript
$done();                    // 中断请求
$done({});                  // 不修改请求
$done({                     // 修改请求（未提供的字段保留原值，空值清除）
  url: "https://new.example.com/",
  headers: {"X-Loon": "true"},
  h2_trailers: {},
  node: "HK"
});
$done({                     // 直接返回响应，跳过上游
  response: { status: 200, headers: {"Content-Type": "application/json"}, body: "{}" }
});
```

## http-response

收到响应后执行，参数与 `http-request` 相同。可用对象：`$request`、`$response.status`、`$response.headers`、`$response.body`、`$response.h2_trailers`（Build 927+）。

```javascript
$done({
  status: 200,
  headers: {"Content-Type": "application/json"},
  body: "{}"
});
```

## cron

按 Cron 表达式定时执行：

```ini
cron "0 8 * * *" script-path=cron.js,tag=定时任务,timeout=300,argument="1234",enable=true
```

支持两种格式：`分 时 日 月 周`（5 位）与 `秒 分 时 日 月 周`（6 位）。

## network-changed

网络环境变化时执行；配置多条时只执行第一条。

```ini
network-changed script-path=network-changed.js,tag=网络变化,timeout=300,argument="1234",enable=true
```

## generic

在 App 中手动触发，可将节点、策略组或规则作为上下文传给脚本（通过 `$environment.params`）：

```ini
generic script-path=generic.js,tag=通用脚本,img-url=location.fill.viewfinder.system,timeout=300,argument="1234",enable=true
```
