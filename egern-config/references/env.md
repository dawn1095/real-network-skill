# 环境变量 env

Egern 支持为**脚本、小组件、模块**配置环境变量（`env`，键值对），脚本中通过 `ctx.env` 访问，使同一脚本无需改代码即可适配不同场景。

## 定义位置

```yaml
scriptings:              # 脚本级（5 种类型均支持）
  - generic:
      name: "my-script"
      script_url: "https://example.com/scripts/my-script.js"
      env:
        API_KEY: "your_api_key"

widgets:                 # 小组件级
  - name: "weather-widget"
    env:
      CITY: "Shanghai"

modules:                 # 模块引用级（模块内脚本/小组件均可收到）
  - url: "https://example.com/module.yaml"
    env:
      API_KEY: "your_api_key"
```

## 脚本中访问

```javascript
export default async function(ctx) {
  const apiKey = ctx.env.API_KEY;
  const resp = await ctx.http.get('https://api.example.com/data', {
    headers: { Authorization: 'Bearer ' + apiKey },
  });
  return await resp.json();
}
```

## 优先级与合并

同一键名多层级存在时，优先级从高到低：**模块 > 小组件 > 脚本**。

示例：脚本定义 `COLOR: "blue"`，小组件定义 `COLOR: "red"`，则 `ctx.env.COLOR === "red"`；脚本其余变量原样保留。

## 适用场景

- **密钥管理**：API Key 放 env，脚本可公开分享不泄露密钥。
- **多实例复用**：同一脚本 + 不同 env 建多个小组件（如同一天气脚本显示不同城市）。
- **模块参数化**：模块作者提供通用功能，用户经 env 传入个性化参数。
- **环境区分**：开发/生产 API 地址切换。

模块作者还可用 `env_schema` 声明变量并自动生成设置 UI（见 `modules.md`）；模块参数替换用 `compat_arguments`（编译期替换文本），env 则是运行时传给脚本。

## 参考来源

- https://egernapp.com/zh-CN/docs/configuration/env
