# 策略组 [Proxy Group]

策略组把多个策略（节点、内置策略、订阅节点）组合成一个可切换的"逻辑节点"，供规则引用。策略可以继续引用其它策略组，形成嵌套。

## 策略组类型

| 类型 | 行为 |
|------|------|
| `select` | 手动选择（默认记住上次选择） |
| `url-test` | 自动选延迟最低者（持续测速） |
| `fallback` | 按顺序选可用者（故障切换） |
| `load-balance` | 在多节点间负载均衡 |
| `ssid` | 按 Wi-Fi SSID 自动切换（可嵌套） |

```ini
[Proxy Group]
🚀 手动切换 = select, DIRECT, Proxy, 🎯 自动测速
🎯 自动测速 = url-test, Proxy, url=http://cp.cloudflare.com/generate_204, interval=600
💡DIRECT = DIRECT
```

## select（手动选择）

```ini
图标名称 = select, DIRECT, Proxy-A, Proxy-B
```

- 列出各备选策略；用户手动选中。
- 选择被持久化（更换节点订阅后若不变会保留）。

## url-test（自动测速）

```ini
名称 = url-test, Proxy, url=http://..., interval=600, tolerance=100
```

- 对所有候选**周期测速**，自动选择延迟最低者。
- `url` 测速地址、`interval` 间隔（秒）、`timeout` 超时、`tolerance` 容忍值（多个节点延迟差小于该值不切换，避免抖动）、`run-after-network-change`。

## fallback（故障切换）

```ini
名称 = fallback, Proxy-A, Proxy-B
```

- 严格按候选顺序，当前节点失败（测速不通）后切换到下一个可用者。
- 常用于双线路/主备机场。

## load-balance（负载均衡）

```ini
名称 = load-balance, Proxy-A, Proxy-B
```

- 在多个节点间分发连接，UDP 支持较好时用于游戏/长连接。

## ssid（按 Wi-Fi 切换）

```ini
名称 = ssid, default = select, "iPhone", DIRECT, "MyHome", Proxy
```

- 根据当前连接 Wi-Fi 的 SSID 选择不同策略分支。
- 需要与设备当前网络配合。

## 通用参数

- `url`、`interval`、`timeout`、`tolerance`：测速相关。
- `filter`：从外部订阅节点中按正则挑选（需订阅节点来自 proxy-provider）。
- `policy-path`：从一个 URL/文件加载策略成员。
- `no-alert`：关闭通知。

## 关联节点订阅

```ini
[Proxy Group]
Proxy = select, filter = 香港|台湾|日本
```

在代理组里用 `filter` 从外部订阅里筛选节点（需先在本组引用 `policy-path` 或该组名与订阅关联）。

## 嵌套策略组

策略组可以引用另一个策略组作为成员，形成层级（如"自动测速"组再作为"手动切换"组的一个选项），实现既有自动又有手动覆盖的经典「手动兜底 + 自动优选」组合。

## 常见任务速查

### 智能策略组（手动兜底 + 自动优选）
```ini
[Proxy Group]
Proxy = select, Auto-Proxy, DIRECT, REJECT
Auto-Proxy = url-test, 机场订阅(filter=.*), url=http://cp.cloudflare.com/generate_204
```

### 按 SSID 家庭/流量切换
```ini
名称 = ssid, default = Proxy, "HomeWiFi", DIRECT
```

## 相关文件

- 节点声明：`policy.md`
- 规则引用：`rules.md`
- 图标订阅等社区方案：见手册

## 参考来源

- https://manual.nssurge.com/proxy-group/...（各类型与参数）
- https://kb.nssurge.com/.../smart-group（智能策略组）