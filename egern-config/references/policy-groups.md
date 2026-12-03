# 策略组 policy_groups

`policy_groups` 组织代理节点并按策略选择出口。**每项以类型名作为 YAML 键**（不是 `type:` 字段），成员字段为 `policies`：

```yaml
policy_groups:
  - select:
      name: Select
      policies:
        - MyProxy
      icon: globe
```

## 支持的类型

`select`（手动选择）、`auto_test`（自动测速）、`smart`（智能选优）、`fallback`（故障转移）、`load_balance`（负载均衡）、`external`（外部资源）、`conditional`（条件选择）。

内置策略：`DIRECT`（直连）、`REJECT`（拒绝）。

## 通用字段（select/auto_test/smart/fallback/load_balance）

| 字段 | 说明 |
|------|------|
| `name` | 必填，全局唯一 |
| `policies` | 子策略列表：节点名 / 其他策略组名 / 内置策略；可省略（仅配置 `urls` 即纯订阅组） |
| `flatten` | 展开嵌套策略组的所有节点显示（常配合 `filter`） |
| `filter` | 正则过滤节点名（如 `(?i)香港\|HK`）；对订阅节点始终生效 |
| `urls` | 订阅 URL 列表（HTTP/HTTPS 或本地路径），节点合并、按名去重，排在静态 `policies` 之后 |
| `update_interval` | 订阅更新间隔（秒），默认 86400；`<=0` 禁用 |
| `block_quic` | 阻止 QUIC；优先级：节点 > 策略组 > 全局 |
| `icon` | SF Symbols 名称或图标 URL |
| `hidden` | 在 UI 中隐藏 |
| `prev_hop` | 前置代理，构建代理链 |
| `latency_test_url` | 组专用测速 URL，优先级高于全局配置 |

## select（手动选择）

仅通用字段。保存用户最后一次选择。

## auto_test（自动测速）

- `interval`：测速间隔秒，默认 600，`<=0` 禁用。
- `tolerance`：切换容差毫秒，默认 100（新节点需快超过此值才切换，防抖动）。
- `timeout`：单节点测速超时秒，默认 5，最大 60。

## smart（智能选优）

跨多轮测速学习节点健康状况（EWMA 平滑、成功率参与排序、切换滞回 + 最小驻留、探测节奏自适应），选出最稳健节点。

- `priorities`（可选）：子策略优先级系数，key 为对名称匹配的正则，value 乘到健康度评分：`<1` 提升优先级、`>1` 降低、`0` 总是优先；按声明顺序首个命中生效，精确匹配写 `^name$`。

```yaml
- smart:
    name: 智能选优
    policies: [HK Premium, HK Standard, 日本节点]
    priorities:
      "^HK Premium$": 0.8
      "(?i)HK": 0.9
      "JP|日本": 1.2
```

## fallback（故障转移）

按顺序取第一个可用者，故障自动后切、恢复自动回切。`interval`（默认 600）/`timeout`（默认 5）用于健康检查。

## load_balance（负载均衡）

- `algorithm`：`hash`（默认，相同目标域名/IP 固定同一节点，出口 IP 稳定）/ `round_robin`（逐连接轮换，出口 IP 不固定）。均跳过健康检查失败节点。

## external（外部资源）

仅有订阅来源的旧形态，等价于在类型组上直接配 `urls`。字段：`name`、`type`（`select`/`auto_test`/`smart`/`fallback`/`load_balance`）、`urls`（必填）+ 各类型对应参数（`filter`/`interval`/`tolerance`/`timeout`/`priorities`/`algorithm`/`update_interval` 等）。不使用 `policies` 与 `flatten`。

```yaml
- external:
    name: 机场订阅
    type: auto_test
    urls:
      - "https://example.com/subscribe"
    filter: "(?i)香港|HK"
    interval: 600
    update_interval: 86400
```

### 订阅文件格式

订阅返回一组代理配置（协议名作键）：

```yaml
proxies:
  - trojan:
      name: 香港节点
      server: hk.example.com
      port: 443
      password: password
      udp_relay: true
```

## conditional（条件选择）

按当前网络环境（Wi-Fi SSID / BSSID / 蜂窝制式）自动选择子策略，规则按顺序首个命中生效：

- `rules`（必填）：`ssid` / `bssid` / `cellular` 三种，各含 `match`（glob，如 `Home-*`、`aa:bb:cc:*`、`LTE`/`NR`）与 `policy`。
- `default_policy`（必填）：全部不匹配时的默认策略。

```yaml
- conditional:
    name: 网络环境
    rules:
      - ssid:
          match: "Home-*"
          policy: DIRECT
      - cellular:
          match: "LTE"
          policy: 自动选择
    default_policy: Select
```

## 参考来源

- https://egernapp.com/zh-CN/docs/configuration/policy_groups
