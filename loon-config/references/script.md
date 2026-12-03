# 脚本（新版语法）

官方文档：https://nsloon.app/docs/Script/script_v2

Loon **3.5.1 (983)** 起的新版语法，统一 Request、Response、Cron、Network Changed、Generic 五类脚本，并为 HTTP 脚本增加多条件匹配。脚本内可用对象见 `script_api.md`。可视化工具：https://nsloon.app/script-builder 、https://nsloon.app/script-converter

主配置 `[Script]`、`[Remote Script]` 和插件 `[Script]` 使用相同语法与校验规则；插件 Script 额外可引用 `[Argument]` 参数。

## 快速开始

```text
HTTP              <request|response> if <condition> then script(<path> [, <argument>]) [with <options>]
Cron              cron <cron-expression> then script(<path> [, <argument>]) [with <options>]
Network Changed   network-changed then script(<path> [, <argument>]) [with <options>]
Generic           generic then script(<path> [, <argument>]) [with <options>]
```

```ini
request if ${url} ~= /^https:\/\/api\.example\.com/i && ${request.method} == "POST" then script("request.js", "source=profile") with tag="Request Script", timeout=20, requires_body=true
```

## 脚本类型

### Request Script
请求发出前匹配执行。省略 `requires_body` 时在 Request Header 阶段执行；`requires_body=true` 等待完整 Body。**同一请求最多执行一条**（按配置顺序取第一条完整命中的规则）。

### Response Script
按请求和原始响应信息匹配。**每条必须包含强制 URL Guard**（`${url} ~= /…/` 必须是整个条件成立的必要条件，不能处于 `||` 可选分支）：

```ini
# 有效
response if ${url} ~= /\/api\// && ${response.status} == 200 then script("success.js")
# 无效：没有 URL Guard；或 URL 不是必要条件
response if ${response.status} == 500 then script("error.js")
response if ${url} ~= /\/api\// || ${response.status} == 500 then script("error.js")
```

### Cron Script
五段（分 时 日 月 周）或六段（秒 分 时 日 月 周）格式。插件可用 String 类型参数提供动态 Cron：`cron ${cron} then script("cron.js")`。

### Network Changed Script
网络变化时触发；同一次网络变化会执行所有已启用的此类脚本。

### Generic Script
从 App 手动执行，每条都是独立操作：

```ini
generic then script("switch-node.js", "region=CN") with tag="Switch Node", img_url="arrow.triangle.swap.system", timeout=30
```

## script(...) 与 $argument

`script(路径[, 参数])`：路径必须是非空固定字符串（本地文件、相对路径或远程 URL），**不能使用变量或模板**。第二个参数决定 `$argument` 类型：

| 配置 | `$argument` 类型 |
|---|---|
| 省略 | `null` |
| String 或 Raw String | String（Loon 不自动解析 JSON/查询串） |
| 插件对象参数 `{${a}, ${b}}` | Object（键为参数名，值保留声明类型） |

插件对象参数规则：花括号只能填当前插件 `[Argument]` 已声明的 `${name}`，不能为空、不能重复；字符串参数与对象参数互斥；本地和普通 Remote Script 无插件参数作用域。

## with 指令属性

```ini
request if ${url} ~= /api/ then script("request.js") with enable=true, tag="API", timeout=20, requires_body=true
```

| 字段 | 类型 | 默认值 | 适用 |
|---|---|---|---|
| `enable` | Boolean | `true` | 全部 |
| `tag` | String | 从脚本路径派生 | 全部 |
| `img_url` | String | 无 | 全部 |
| `timeout` | Number | Request/Response `20`，其他 `300` | 全部 |
| `debug` | Boolean | `false` | 全部 |
| `requires_body` | Boolean | `false` | 仅 Request/Response |
| `binary_body_mode` | Boolean | `false` | 仅 Request/Response |

- 字段名区分大小写、snake_case、不能重复，未知字段导致当前规则无效
- `requires_body` 决定是否等待完整 Body；`binary_body_mode` 只决定 Body 用 `Uint8Array` 表示，不会自动开启 `requires_body`
- 插件中 `enable`/`timeout`/`debug` 可动态引用 `[Argument]` 参数（如 `with enable=${enabled}, timeout=${script_timeout}, debug=${script_debug}`）；`tag`、`img_url`、`requires_body`、`binary_body_mode` 不接受变量

## 条件表达式

与新版 Rewrite 的条件语法一致（见 `rewrite.md`），差异：

- **不支持命名捕获**：URL 正则只判断命中，需要捕获内容时在 JavaScript 中对 `$request.url` 再次执行正则
- 可用变量：`${url}`、`${request.method}`、`${request.header['name']}`、`${response.status}`、`${response.header['name']}`、插件参数
- 暂不支持 Body 条件、`!=`/`!~`/逻辑非/大小比较
- 正则 flags：`i`、`m`、`s`

## 匹配与执行规则

- HTTP 第一条命中仅适用于 Request / Response Script；Request 和 Response 分别最多一条，互不占用
- 与 Rewrite 的禁用关系：
  - Request 阶段产生终止响应时，Request/Response Script 均不执行
  - Request Body Rewrite 或 Mock 命中时，Request Script 不执行
  - Response Body Rewrite 命中时，Response Script 不执行
  - 只修改 Request Header 的 Rewrite 不新增禁用
- Request 条件读取 Request Rewrite 处理后的 URL/Method/Header；Response 最终条件读取**原始** Response Status/Header

## 新旧语法对照

```ini
# 旧
http-request ^https?:\/\/api\.example\.com script-path=request.js, requires-body=true, argument="hello", timeout=20, tag=Request
# 新
request if ${url} ~= /^https?:\/\/api\.example\.com/i then script("request.js", "hello") with tag="Request", timeout=20, requires_body=true

# 旧
cron "0 8 * * *" script-path=cron.js, argument="daily", timeout=300, tag=Daily
# 新
cron "0 8 * * *" then script("cron.js", "daily") with tag="Daily", timeout=300

# 旧
generic script-path=tool.js, argument="manual", img-url=tool.system, tag=Tool
# 新
generic then script("tool.js", "manual") with tag="Tool", img_url="tool.system"
```

旧 HTTP URL 正则默认忽略大小写，转换时保留 `i` flag；`requires-body`、`binary-body-mode`、`img-url` 分别对应新字段 `requires_body`、`binary_body_mode`、`img_url`。

## 完整示例

```ini
[Argument]
enabled = switch,true,tag=启用
region = select,"CN","US","JP",tag=地区
level = select,1,2,3,type=number,tag=等级
cron = input,"0 8 * * *",tag=执行时间

[Script]
request if ${enabled} == true && ${url} ~= /\/order/ && ${request.method} == "POST" then script("order.js", {${region}, ${level}}) with enable=${enabled}, tag="Order", timeout=20, requires_body=true

response if ${url} ~= /\/account/ && ${response.status} == 200 && ${response.header['Content-Type']} ~= /application\/json/i then script("response.js", {${region}}) with tag="Account Response", timeout=20, requires_body=true

cron ${cron} then script("cron.js", {${region}, ${level}}) with enable=${enabled}, tag="Scheduled Task", timeout=300

network-changed then script("network.js", {${region}}) with tag="Network Changed", timeout=30

generic then script("tool.js", `{"action":"switch"}`) with tag="Switch Tool", img_url="arrow.triangle.swap.system", timeout=30
```
