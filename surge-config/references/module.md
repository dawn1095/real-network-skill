# 模块（.sgmodule）

模块是 Surge 的扩展单位，本质是一份配置片段，可叠加在主机配置之上。模块优先级**高于**主机配置。

## 模块的基本结构

```ini
#!name=示例模块
#!desc=示例描述
#!arguments=...
#!REQUIREMENT expansion=1.8
```

- `#!name`：模块名称。
- `#!desc`：模块描述。
- `#!REQUIREMENT`：最低版本要求。
- 模块内可包含 `[Rule]`、`[Script]`、`[URL Rewrite]`、`[MITM]` 等任意 Section。

## 模块与主配置组合指令

| 指令 | 作用 |
|------|------|
| `%APPEND%` | 将模块内容**追加**到主机配置对应 Section 尾部 |
| `%INSERT%` | **插入**到对应 Section 头部 |
| 直接书写 | 模块中对应 Section 内容**合并/覆盖**主机配置（按规则） |

模块 `[MITM]` 部分通常需要 `%APPEND%` 才能把 hostname 追加到主配置而不覆盖。

## 参数化（#!arguments）

模块通过 `#!arguments` 声明参数表，供用户填入密钥/偏好（如用户名、token）。带参数的模块在导入时会提示配置。

## 常见用法

1. **去广告模块**：`[Rule]` + REJECT + 规则集。
2. **脚本模块**：`[Script]` + `#!name`，封装定时任务 / 请求处理。
3. **重写模块**：`[URL Rewrite]` / `[Header Rewrite]` + `[MITM]`。
4. 分享给他人时，把参数用 `#!arguments` 暴露，避免硬编码密钥。

## 快速排查

- 模块不生效：检查是否在 `[Module]` 或已导入、优先级、`%APPEND%` 缺失。
- MITM 不覆盖：需要 `%APPEND%` 到 hostname。
- 版本报错：`#!REQUIREMENT` 是否高于当前版本。

## 相关文件

- 主配置结构：`profile.md`
- 脚本：`scripting.md`

## 参考来源

- https://manual.nssurge.com/module.html（模块系统）