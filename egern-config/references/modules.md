# 模块 modules

模块是预设定的配置片段，启用后合并进主配置。可包含规则、URL/Header/Body 重写、Map Local、脚本、MITM、HTTP 抓包、小组件、DNS 等。顶层键为 `modules`。

## 主配置中引用模块

```yaml
modules:
  - name: "广告过滤"          # 可选：覆盖模块内名称
    url: "https://example.com/adblock.yaml"   # 必填：本地路径或远程链接
    enabled: true
    update_interval: 86400    # 远程模块更新间隔（秒），默认 86400
    compat_arguments:         # 覆盖模块参数（占位符替换）
      API_KEY: "your_api_key"
      REGION: "cn"
    env:                      # 传给模块内脚本/小组件的环境变量（优先级最高）
      REFRESH_INTERVAL: "300"
```

## 模块文件格式

模块文件本身是 YAML，含元信息与配置内容两部分。

### 元信息字段

`name`、`description`、`author`、`homepage`、`manual`（使用说明 URL）、`icon`（SF Symbols 或 URL）、`open_url`、`compat_arguments`（参数默认值）、`compat_arguments_desc`、`env_schema`。

`env_schema`：声明环境变量并在模块设置页自动生成 UI 控件。`options: ["true","false"]` 生成开关；其他 options 生成选择器；无 options 生成文本框。

```yaml
env_schema:
  TITLE:
    name: 标题
    description: 显示的标题文字
    default_value: "默认标题"
  ENABLE_FEATURE:
    options: ["true", "false"]
  THEME:
    options: [light, dark, auto]
```

### 配置内容字段（与主配置合并）

`dns`、`rules`、`url_rewrites`、`header_rewrites`、`body_rewrites`、`map_locals`、`scriptings`、`mitm`、`http_captures`、`widgets`、`bypass_tunnel_proxy`、`real_ip_domains`。

```yaml
name: "广告过滤模块"
description: "过滤常见广告和追踪器"
icon: "shield.fill"

rules:
  - domain_suffix:
      match: "ad.example.com"
      policy: REJECT

url_rewrites:
  - match: "^https://ads\\.example\\.com"
    location: "https://reject/"
    status_code: 307

mitm:
  hostnames:
    includes:
      - "*.example.com"
```

## 参数替换（compat_arguments）

1. 模块文件在 `compat_arguments` 声明参数默认值，正文用 `{{{参数名}}}` 占位符引用。
2. 主配置的模块引用通过自身 `compat_arguments` 覆盖。
3. 加载时占位符替换为用户值，未提供则用默认值。

```yaml
# 模块文件 custom.yaml
compat_arguments:
  REGION: "cn"
  TIMEOUT: 30
rules:
  - domain_suffix:
      match: "{{{REGION}}}.example.com"   # 字符串字段 → 占位符加引号
scriptings:
  - http_request:
      name: "Example"
      match: "^https://example\\.com"
      script_url: "https://example.com/s.js"
      timeout: {{{TIMEOUT}}}              # 数字字段 → 不加引号
```

规则与限制：

- **只有模块文件中声明的键才会被替换**，仅引用中提供而未声明的键被忽略。
- **引号写法决定类型**：字符串字段加引号（保证结果是字符串）；数字/布尔字段不加引号。
- 加引号占位符的值中避免 `"`、`\`、换行（会破坏外层引号生成非法 YAML；含 `:` 或 `,` 没问题）。

## 使用建议

- 先启用一个广告过滤/规则模块确认正常再叠加，便于定位冲突。
- 模块间及模块与主配置可能存在规则冲突，注意生效顺序。

## 参考来源

- https://egernapp.com/zh-CN/docs/configuration/modules
- 模块转换工具：https://gen.egernapp.com/
