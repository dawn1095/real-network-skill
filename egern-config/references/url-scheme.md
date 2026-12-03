# URL Scheme

所有 URL Scheme 均支持 `x-success` 参数用于完成回调：`egern:/start?x-success=myapp://callback`

| 用途 | Scheme |
|------|--------|
| 启动 VPN | `egern:/start` |
| 停止 VPN | `egern:/stop` |
| 添加配置文件 | `egern:/profiles/new?name=name&url=url` |
| 添加代理服务器 | `egern:/proxies/new` |
| 添加策略组 | `egern:/policy_groups/new?type=type&external_type=external_type&name=name&policy=policy&url=url` |
| 添加订阅 | `egern:/subscriptions/new?url=url` |
| 添加规则 | `egern:/rules/new?type=domain&match=match&policy=DIRECT` |
| 添加模块 | `egern:/modules/new?name=name&url=url` |
| 打开连接列表 | `egern:/connections` |
| 打开连接详情 | `egern:/connections/id`（`id` 必填） |

## 参数要点

- `profiles/new`：`url` 必填，`name` 可选。
- `policy_groups/new`：`type` 默认 `external`；`external_type` 默认 `auto_test`；`name`/`policy`/`url` 可选。
- `subscriptions/new`：`url` 可选。
- `rules/new`：`type` 默认 `rule_set`（如 `domain`、`domain_keyword`）；`match` 为匹配项（如 `example.com`）；`policy` 如 `DIRECT`。
- `modules/new`：`url` 必填（模块文件 URL），`name` 可选。

## 参考来源

- https://egernapp.com/zh-CN/docs/url-scheme
