# 复写（新版语法）

官方文档：https://nsloon.app/docs/Rewrite/rewrite_v2

Loon **3.5.1 (978)** 起的新语法。旧语法见 `rewrite_legacy.md`，两者可混用、按配置顺序执行。可视化工具：https://nsloon.app/rewrite-builder

**生效范围**：仅对 HTTP 和经过 MitM 解密的 HTTPS 请求生效，并在规则匹配前执行。

## 基本格式

```text
<phase> if <condition> then <action> [| <action> ...]
```

```ini
# 为请求设置 Header
request if ${url} ~= /^https:\/\/api\.example\.com/ then request.header.set("X-Loon", "true")
# 修改 JSON 响应
response if ${url} ~= /^https:\/\/api\.example\.com\/profile$/ && ${response.status} == 200 then response.json.replace("data.vip", true)
# 多个 Action 用 | 连接，从左到右执行
request if ${url} ~= /api/ then request.header.set("X-A", "1") | request.header.del("Cookie")
```

| 阶段 | 执行时机 | 可用数据 |
|---|---|---|
| `request` | 请求发出前 | URL、请求方法、请求 Header |
| `response` | 收到响应 Header 后 | 请求数据、响应状态码、响应 Header |

一条普通 Rewrite 不能同时含请求 Action 和响应 Action。`response.body.mock(...)` 例外（请求发出前提前生成响应）。

## 条件表达式

- 比较操作符：`==` 精确比较完整值；`~=` 正则查找匹配（需完整匹配时显式写 `^` 和 `$`）
- 逻辑操作符：`&&`、`||`、`()`；优先级 `比较 > && > ||`
- 正则格式 `/pattern/flags`，flags 支持 `i`（忽略大小写）、`m`（多行）、`s`（`.` 匹配换行）

### 变量

| 变量 | 类型 | request | response |
|---|---|:-:|:-:|
| `${url}` | String | ✓ | ✓ |
| `${request.method}` | String | ✓ | ✓ |
| `${request.header['name']}` | String 或 null | ✓ | ✓ |
| `${response.status}` | Number | — | ✓ |
| `${response.header['name']}` | String 或 null | — | ✓ |

Header 名称查找不区分大小写；不存在为 `null`，存在但值为空为 `""`。插件参数（`[Argument]`）可直接用 `${参数名}` 引用，类型保留 String/Number/Boolean。不支持在条件中读取 Body。

### 条件正则捕获

`as <name>` 保存匹配结果，在 Action 中用 `${name.0}`（完整匹配）、`${name.1}`（第一个捕获组）引用：

```ini
request if ${url} ~= /^https:\/\/api\.shop\.com\/item\/(\d+)/ as item then request.header.set("X-Item-ID", "${item.1}")
```

限制：`as` 只能用于 `~=`；捕获名唯一且不能与插件参数重名；被引用的捕获条件必须经过所有成功路径（不能在 `||` 可选分支中）。注意区分：Action 自带正则的捕获用 `$0`/`$1`（仅当前 Action 内有效），两套语法不通用。

## 值与字符串

- 字面量：String 双引号 `"CN"`、Number `200`、Boolean `true`、Null `null`、Regex `/…/i`
- 双引号字符串支持 `${...}` 模板与转义（`\"` `\\` `\n` `\r` `\t` `\${`）
- 反引号原始字符串 `` `...` ``：不处理转义、不展开变量，适合固定 JSON/HTML；两个连续反引号表示一个字面量反引号
- 新语法不按空格拆分整行，不再需要 `\x20` 表示空格

## Action 速查

所有 Action 使用位置参数（不写参数名），可选参数从最右侧省略。

```text
url.replace(String)                                  # 用 if 中唯一必选 URL 正则做替换范围
redirect(Number, String)                             # 状态码支持 302、307；保留正则未命中的 URL 内容
reject(Number[, String])                             # 指定状态码（100-599）与可选文本
reject_img(Number) / reject_dict(Number) / reject_array(Number) / reject_video(Number)

request.header.add/set(String, String) / del(String) / replace(String, Regex, RegexReplacement)
response.header.add/set/del/replace(...)             # 同上

request.body.replace(Regex, RegexReplacement)
response.body.replace(Regex, RegexReplacement)

request.json.add(String, Any) / delete(String) / replace(String, Any) / jq(String) / jq_file(String)
response.json.add/delete/replace/jq/jq_file(...)     # JSON Path 点分格式，数组下标 [n]

request.body.mock(String, String[, Boolean])         # 内容类型、内联 Body、是否 Base64
request.body.mock_file(String, String[, Boolean])    # 内容类型、资源文件、是否 Base64
response.body.mock(String, String[, Number[, Boolean]])
response.body.mock_file(String, String[, Number[, Boolean]])
```

要点：

- `header.replace` 与 `body.replace` 的替换内容支持当前 Action 正则的 `$0`–`$n`，也可用 `${...}` 变量
- `url.replace`/`redirect` 要求 `if` 中有且只有一个所有成功路径都经过的 `${url} ~= /…/` 条件（不能在 `||` 可选分支中），参数中不能用 `$n`
- `reject(200, "{}")` 返回普通文本；要 JSON Content-Type 用 `reject_dict(200)` / `reject_array(200)`
- JSON Action 只在 Body 是有效 JSON 时生效
- Mock 内容类型：`json`、`text`、`text/event-stream`、`css`、`html`、`javascript`、`plain`、`png`、`gif`、`jpeg`、`tiff`、`svg`、`mp4`、`form-data`
- `mock_file` 支持本地/远程 URL；第四参数 `true` 表示文件内容为 Base64；需设置 Base64 必须先填状态码
- **批量数组参数**：header/body.replace/json.add|delete|replace 支持数组多组参数，各参数数组长度必须一致、不能与单值混用、不能为空或嵌套：

```ini
request if ${url} ~= /api/ then request.header.set(["X-A", "X-B"], ["1", "2"])
response if ${url} ~= /api/ then response.json.delete(["data.ads", "data.tracking"])
```

### Mock 响应 Body 限制

1. 一条 Rewrite 只能包含一个 `response.body.mock*`
2. 除 Mock 外只能组合 `response.header.*` Action
3. `if` 条件和 Mock 参数不能引用 `${response.status}` 或响应 Header（尚未生成）
4. Loon 先生成 Mock 响应，再按配置顺序执行全部 Header Action

## 执行规则

- 同一阶段所有匹配成功的 Rewrite 按配置顺序执行；来源优先级**本地配置 > 插件**
- 同一条 Rewrite 内 Action 按 `|` 从左到右执行；某个 Action 运行失败时保留已完成修改、跳过并记录、继续后续
- 参数数量/类型/正则错误属配置错误，加载时拒绝整条（错误信息含行号）

## 新旧语法迁移

| 旧 Action | 新 Action |
|---|---|
| `header` | `url.replace(...)` |
| `302`、`307` | `redirect(...)` |
| `reject`、`reject-200` | `reject(...)` |
| `reject-img` / `reject-dict` / `reject-array` / `reject-video` | `reject_img(...)` / `reject_dict(...)` / `reject_array(...)` / `reject_video(...)` |
| `header-add`、`header-replace`、`header-del` | `request.header.*` |
| `response-header-*` | `response.header.*` |
| `request-body-replace-regex` / `response-body-replace-regex` | `*.body.replace(...)` |
| `request-body-json-*` / `response-body-json-*` | `*.json.*` |
| `mock-request-body` / `mock-response-body` | `*.body.mock(...)` |

旧 `header`/`302`/`307` 替换内容中的 `$n` 转换时会为行首 URL 正则生成捕获名并改为 `${名称.n}`；一行内多组同类操作转换为批量数组参数。

## 完整示例

```ini
[Argument]
enabled = switch,true,tag=启用
price = input,9.99,type=number,tag=价格
region = select,"CN","US","JP",tag=地区

[Rewrite]
request if ${enabled} == true && ${request.method} == "GET" && ${url} ~= /^https:\/\/api\.shop\.com\/item\/(\d+)/ as item && ${request.header['X-Region']} == ${region} then request.header.set("X-Item-ID", "${item.1}") | request.header.set("X-Region", "${region}")

response if ${enabled} == true && ${url} ~= /^https:\/\/api\.shop\.com\/item\/(\d+)/ as item && ${response.status} == 200 then response.json.replace("data.price", ${price}) | response.header.set("X-Rewritten-Item", "${item.1}")
```
