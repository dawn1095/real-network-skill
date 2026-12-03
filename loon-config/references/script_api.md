# Script API

官方文档：https://nsloon.app/docs/Script/script_api

Loon 脚本运行时提供的全局变量和方法。异步 API 完成后再调用 `$done()`；同步 API 得到结果后可立即调用。

## 基本约定

- 每次脚本执行只调用一次 `$done()`；异步任务尚未回调时不要提前调用
- 二进制内容使用 `Uint8Array`；字符串/Base64/十六进制不会自动转换，需自行编解码
- `$httpClient` 和 `$dns.query` 错误通过 callback 返回；gzip/AES 是同步 API，失败抛异常，用 `try/catch`
- 新增压缩/AES/DNS API 要求 **Loon Build ≥ 988**

## 基础 API

```javascript
console.log(value)                    // 写入脚本日志；对象和 Error 会被序列化
setTimeout(callback, delay, ...args)  // 延迟指定毫秒执行一次
setInterval(callback, delay, ...args) // 与 setTimeout 行为相同，只执行一次，不会自动重复！
```

需要周期执行时在 callback 中再次调用 `setTimeout`；运行时没有可靠的 `clearTimeout`/`clearInterval`。

## 运行上下文

| 对象 | 说明 |
|---|---|
| `$loon` | 设备与 Loon 版本字符串（如 `iPhone15,2 18.0 3.2.0(1000)`） |
| `$script.name` / `$script.startTime` | 当前脚本名称或 Tag / 开始时间 |
| `$argument` | 配置的脚本参数：未配置为 `undefined`/`null`；普通参数为 String；插件参数列表为 Object（保留 String/Number/Boolean 类型） |
| `$environment.params` | Generic 等入口的运行参数：`node`、`nodeInfo`（不含敏感字段）、`policyGroup`、`proxyChainInfo`；无参数时 `$environment` 可能不存在 |
| `$request` | `url`、`method`、`headers`、`h2_trailers`（Build 927+）、`body`（需 `requires_body=true`；`binary_body_mode=true` 时为 Uint8Array） |
| `$response` | `status`、`headers`、`h2_trailers`、`body`（同上） |

## 配置 API

```javascript
$config.getConfig()                          // 同步返回配置摘要 JSON 字符串（running_model: 0 直连/1 分流/2 代理、final、all_policy_groups 等）
$config.setSelectPolicy(policyName, selectName)   // 同步切换策略组选择；支持两个等长字符串数组批量切换
$config.getSubPolicies(policyName, callback)      // 异步读取策略组可选策略（callback 收到 JSON 字符串）
$config.getSelectedPolicy(policyName)             // 同步返回策略组当前选择的子策略
$config.setRunningModel(model)                    // 同步设置运行模式：0/1/2
```

兼容别名：`getPolicy` = `getSelectedPolicy`；`getSubPolicys` = `getSubPolicies`。

## 本地存储

存储值以字符串保存；省略 Key 时使用 `$script.name` 作为默认 Key。

```javascript
$persistentStore.write(value, [key])   // 同步写入；value 传 undefined/null 删除该 Key
$persistentStore.read([key])           // 同步读取；Key 不存在返回空值
$persistentStore.remove()              // 清空脚本存储 API 保存的全部数据（非删除默认 Key）
```

不要用空字符串、`0`、`false` 代替删除操作；`remove()` 返回值不作成功判断依据。

## 通知

```javascript
$notification.post(title, subtitle, content, [attach], [delay])
// attach 为字符串：点击通知打开的链接
// attach 为对象：{ openUrl: "loon://...", mediaUrl: "https://... 或 data:image/png;base64,... 或纯 Base64", clipboard: "复制文字" }
// delay 单位毫秒
```

图片支持 PNG/JPEG/GIF/WebP；解码失败记录 `ScriptNotificationImage` 日志且不发送该条。

## HTTP Client

```javascript
$httpClient.get/post/head/delete/put/options/patch(urlOrOptions, callback)
function callback(error, response, data) {}   // error 失败时为错误字符串；response 含 status/headers/可选 h2_trailers；data 为字符串或 Uint8Array
```

| 参数 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `url` | String | 无 | 必填 |
| `timeout` | Number | `5000` | 超时（毫秒） |
| `headers` | Object | 空 | 请求 Header |
| `body` | String / Uint8Array | 空 | 请求 Body |
| `body-base64` | Boolean | `false` | Body 为 Base64 时解码发送（Build 612+） |
| `node` | String | 当前路由 | 指定 `DIRECT`、节点或策略组 |
| `binary-mode` | Boolean | `false` | 强制以 Uint8Array 返回响应 Body |
| `auto-redirect` | Boolean | `true` | 自动跟随重定向（Build 660+） |
| `auto-cookie` | Boolean | `true` | 同一次脚本执行中保存并复用 Cookie（Build 662+） |
| `insecure` | Boolean | `true` | 允许不受信任的 TLS 证书 |
| `alpn` | String | `h1` | `h1` 或 `h2`（Build 715+） |

## 工具 API

```javascript
$utils.geoip(ip)     // 本地 GeoIP 库查询 ISO 3166 国家/地区代码（同步）
$utils.ipasn(ip)     // 本地 ASN 库查询 ASN（同步）
$utils.ipaso(ip)     // 本地 ASN 库查询自治系统组织名称（同步）
$utils.gzip(data)        // Build 988+；Uint8Array → gzip Uint8Array；错误码 COMPRESSION_FAILED
$utils.ungzip(data)      // 解压 gzip；错误码 DECOMPRESSION_FAILED
```

## AES API（Build 988+）

只处理原始字节；`key` 是 16/24/32 字节 Uint8Array，不是密码字符串。`mode`/`padding` 不区分大小写。

| 模式 | IV/Nonce | Padding | AAD | Tag |
|---|---|---|---|---|
| `ecb` | 省略 | `pkcs7`/`none` | 不使用 | 无 |
| `cbc` | 16 字节 | `pkcs7`/`none` | 不使用 | 无 |
| `ctr` | 16 字节 | 不使用 | 不使用 | 无 |
| `gcm` | 12 字节 | 不使用 | 可选 | 加密返回、解密必填，16 字节 |

```javascript
var encrypted = $crypto.aes.encrypt(plaintext, { mode, key, iv, padding?, aad? });
// 返回 { ciphertext, tag? }；GCM 的 tag 不拼接到密文尾部
var plaintext = $crypto.aes.decrypt(ciphertext, { mode, key, iv, padding?, aad?, tag? }); // GCM 解密必须带 tag
```

同一 Key 下不得重复使用 CTR 的 IV 或 GCM 的 Nonce；ECB 不适合保护一般业务数据。错误码通常为 `AES_FAILED`。

## DNS API（Build 988+）

```javascript
$dns.query({ domain, protocol?, server?, timeout? }, function (error, result) {})
// protocol: auto(默认)/udp/doh/doh3/quic；非 auto 必须提供 server
// timeout: 每轮查询超时毫秒，默认 3000
// 成功 result: { domain, protocol, server, fromCache, answers: [{name, type: "A"|"AAAA"|"CNAME", value, ttl}] }
// 固定同时查询 A 和 AAAA，结果可能含 CNAME
```

服务器格式识别（`auto` 时）：IP/`IP:Port`/`system` → UDP；`http(s)://` → DoH；`h3://` → DoH3；`quic://` → DoQ。HTTPS URL 执行 DoH3 需显式 `protocol:"doh3"`。错误码：`INVALID_ARGUMENT`、`UNSUPPORTED_PROTOCOL`、`INVALID_SERVER`、`TIMEOUT`、`NO_ANSWER`、`QUERY_FAILED`、`UNAVAILABLE`/`TUNNEL_UNAVAILABLE`。

## $done()

```javascript
$done()                  // 结束普通/Cron/Generic 脚本
$done({ title, content })   // Generic 可返回结果对象供入口展示
$done({})                // 放行原请求/响应，不修改
$done({ url, headers, body, h2_trailers, node, policy })   // 修改请求；提供 headers 时先复制原 Header
$done({ response: { status, headers, body } })             // Request Script 直接返回响应
$done({ status, headers, body, h2_trailers })              // 修改响应（status 或 statusCode）
```

修改响应 Body 后，Loon 自动处理 Content-Length、Transfer-Encoding、Content-Encoding 等 Header。

## 公开 API 清单

| 分类 | API |
|---|---|
| 基础 | `console.log`、`setTimeout`、`setInterval` |
| 上下文 | `$loon`、`$script`、`$argument`、`$environment`、`$request`、`$response` |
| 配置 | `$config.getConfig`、`setSelectPolicy`、`getSubPolicies`、`getSelectedPolicy`、`setRunningModel`（兼容 `getPolicy`、`getSubPolicys`） |
| 存储 | `$persistentStore.write`、`read`、`remove` |
| 通知 | `$notification.post` |
| HTTP | `$httpClient.get/post/head/delete/put/options/patch` |
| 工具 | `$utils.geoip`、`ipasn`、`ipaso`、`gzip`（988+）、`ungzip` |
| 加密 | `$crypto.aes.encrypt`、`decrypt`（988+） |
| DNS | `$dns.query`（988+） |
| 完成 | `$done` |
