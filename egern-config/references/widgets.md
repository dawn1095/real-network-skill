# 小组件 widgets

顶层键为 `widgets`。小组件通过 **`generic` 类型脚本**返回 JSON DSL，由 Egern 渲染为原生视图，支持主屏幕与锁定屏幕。

## 配置结构

```yaml
scriptings:
  - generic:
      name: "weather-widget"
      script_url: "https://example.com/scripts/weather.js"
      timeout: 20

widgets:
  - name: "weather-widget"      # 必填，唯一
    # script_name: "weather-widget"  # 可选：关联脚本，缺省用同名脚本
    env:                        # 传给脚本的环境变量
      CITY: "Shanghai"
```

- `name`：小组件名称；`script_name`：关联的 `generic` 脚本名（缺省取同名脚本）；`env`：环境变量。

## 添加到主屏幕

长按主屏幕 → `+` → 搜索 `Egern` → 选尺寸 → 长按组件 `编辑小组件` 选择名称。锁定屏组件在锁屏编辑中选择。

## 脚本形式

```javascript
export default async function(ctx) {
  return {
    type: 'widget',
    children: [
      { type: 'text', text: 'Hello!', font: { size: 'title2', weight: 'bold' },
        textColor: '#FFFFFF' },
    ],
    backgroundColor: '#2D6A4F',
    padding: 16,
  };
}
```

脚本上下文：`ctx.widgetFamily`（尺寸系列：`systemSmall/Medium/Large/ExtraLarge`、`accessoryCircular/Rectangular/Inline`）、`ctx.env`、`ctx.http`。

## DSL 元素类型

`widget`（根容器，垂直布局）/ `stack`（弹性容器，`direction: row|column`、`alignItems: start|end|center`）/ `text` / `image` / `spacer`（`length` 固定长度，省略则弹性）/ `date`（实时日期，`format: date|time|relative|offset|timer`）。

## 通用属性

| 属性 | 适用 | 说明 |
|------|------|------|
| `url` | widget/stack/text/image/date | 点击打开的链接 |
| `flex` | 全部 | 按比例分配父容器剩余空间 |
| `padding` | widget/stack | 数值或数组：`[纵,横]` 或 `[上,右,下,左]` |
| `gap` | widget/stack | 子元素间距 |
| `backgroundColor` / `backgroundGradient` / `backgroundImage` | widget/stack | 背景色/渐变/图片（data URI，优先级最高） |
| `width` / `height` | stack/image | 尺寸 |
| `borderRadius` / `borderWidth` / `borderColor` | stack/image | 圆角（`"auto"` 匹配系统圆角）与边框 |
| `opacity` | text/image/date | 0.0~1.0 |
| `shadowColor` / `shadowRadius` / `shadowOffset` | text/image/date/stack | 阴影 |

## text 专有

`text`（支持 `\n`）、`font`、`textColor`、`textAlign`（`left|center|right`）、`maxLines`、`minScale`（0.0~1.0 自适应缩小）。

## image 专有

`src` 三种来源：SF Symbol（`sf-symbol:wifi`，`color` 仅对其生效）、Base64 位图（`data:image/png;base64,...`）、内联 SVG（`data:image/svg+xml,<svg .../>`，属性用单引号，须含 `xmlns` 与 `viewBox`，≤512KB）。`resizeMode: contain|cover`、`resizable`。

## date 专有

`date`（ISO 8601）、`format`、`font`、`textColor`、`textAlign`、`maxLines`、`minScale`。系统实时更新显示。

## 复合类型

- **Color**：`#RRGGBB` / `#RRGGBBAA` / `rgba(R,G,B,A)` / 自适应 `{"light": "#000", "dark": "#FFF"}`。
- **Font**：`{"size": "headline"|"title2"|...|数值, "weight": "regular|semibold|bold"|..., "family": "Menlo"}`；语义字号 largeTitle(34)/title(28)/title2(22)/title3(20)/headline(17)/body(17)/callout(16)/subheadline(15)/footnote(13)/caption1(12)/caption2(11)。
- **Gradient**：`{"type": "linear|radial|angular", "colors": [...], "stops": [...]}`；linear 加 `startPoint`/`endPoint`，radial 加 `center`/`startRadius`/`endRadius`，angular 加 `center`/`startAngle`/`endAngle`。
- **widget 根容器**额外支持 `refreshAfter`（ISO 8601 时间后刷新）。

## 快速排查

1. **不渲染**：脚本须返回以 `type: 'widget'` 为根的合法 DSL。
2. **拿不到数据**：检查 `ctx.env` 变量名、`ctx.http` 请求与超时。
3. **数据不更新**：iOS 有刷新周期；可在 DSL 用 `refreshAfter` 提示。

## 参考来源

- https://egernapp.com/zh-CN/docs/configuration/widgets
