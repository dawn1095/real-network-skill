# URL/头部/正文重写

官方文档：https://lowertop.github.io/Shadowrocket/#url重写

## URL 重写

修改 HTTP(S) 请求/响应，动态拦截并修改 URL 或内容。

位于 `[URL Rewrite]` 字段

- UI 编辑：配置文件 ⓘ > URL重写
- 文本编辑：编辑纯文本 > `[URL Rewrite]`

重写类型：HEADER、302、307 以及其他代理策略。

支持隐式参数 `always-reject-url-rewrite`。

---

## 头部重写

请求头/响应头重写功能。

位于 `[Header Rewrite]` 字段

- UI 编辑：配置文件 ⓘ > 头部重写
- 文本编辑：编辑纯文本 > `[Header Rewrite]`

### 类型
- `http-request`：作用于请求头
- `http-response`：作用于响应头

### 行为
- `header-del`：删除指定字段
- `header-add`：添加字段及值
- `header-replace`：替换字段值
- `header-replace-regex`：使用正则替换字段值

### 常用字段
Content-Type、User-Agent、Accept-Language、Authorization、Host、Referer、Cookie、X-Forwarded-For、Location 等

---

## 正文重写

请求体/响应体重写功能，支持 jq 语法。

位于 `[Body Rewrite]` 字段

- UI 编辑：配置文件 ⓘ > 正文重写
- 文本编辑：编辑纯文本 > `[Body Rewrite]`

### 类型
- `http-request`：作用于请求体
- `http-response`：作用于响应体
- `http-request-jq`：jq 语法处理请求体
- `http-response-jq`：jq 语法处理响应体

### 表达式
正则表达式用于匹配目标网站 URL
