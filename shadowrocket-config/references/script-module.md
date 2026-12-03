# 脚本与模块

官方文档：https://lowertop.github.io/Shadowrocket/#脚本

## 脚本

通过 JavaScript 脚本实现高级处理逻辑。

位于 `[Script]` 字段

- UI 编辑：配置文件 ⓘ > 脚本
- 文本编辑：编辑纯文本 > `[Script]`

### 脚本类型
| 类型 | 说明 |
|------|------|
| http-request | 修改 HTTP 请求 |
| http-response | 修改 HTTP 响应 |
| event | 指定事件发生时运行 |
| rule | 作为规则使用 |
| dns | 作为 DNS 解析器 |
| cron | 指定时间运行 |

### 引擎
| 引擎 | 适用场景 |
|------|---------|
| auto | 自动选择 |
| jsc | 小型、简单、频繁调用（规则、DNS 等） |
| webview | 复杂、高内存需求（解析 MB 级 JSON） |

⚠️ http-request/http-response 配置 `engine=auto` 时默认使用 WebView，建议明确指定。

### 示例
```
[Script]
script = type=rule,script-path=rule.js
```

---

## 模块

模块是提供额外功能的插件或扩展项，写法与配置文件相同，优先级高于配置文件。

### 下载远程模块
配置 > 模块 > 右上角 ➕ > 填写链接 > 下载

### 本地新建模块
配置 > 模块 > 新建模块 > 编辑后保存

⚠️ 模块 `[MITM]` 部分需加 `%APPEND%`，表示插入而非覆盖：
```
[MITM]
hostname = %APPEND% 主机名
```

### 模块管理
配置 > 模块 > 模块区域右上角 ···，可排序、批量删除/启用/禁用模块

### 注意事项
- 需开启 HTTPS 解密或使用证书模块，才能使包含 MITM 的模块生效
- 大多数模块仅在全局路由设为配置时生效
- iOS 15 后 NE 内存限制增加到 50 MB，低版本可能因内存不足导致模块失效

---

## 编辑参数

用于对模块中的参数进行动态修改，内容不会因模块更新丢失。

保存位置：iCloud > Shadowrocket > Modules > 同名 *.meta 文件

### 示例
```
#!name=证书模块
#!desc=需要以编辑参数的方式启用并填写完整
#!arguments=证书模块:false, 证书内容:此处粘贴证书内容, 证书密码:此处粘贴证书密码

[MITM]
enable=}
ca-passphrase=}
ca-p12=}
```
