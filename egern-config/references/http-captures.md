# HTTP 抓包 http_captures

顶层键为 `http_captures`，定义要记录请求/响应的域名 glob 通配符列表。抓取 HTTPS 需要 MITM 解密（见 `mitm.md`）。

## 简单格式（字符串数组）

```yaml
http_captures:
  - "*.example.com"
  - "test.com"
```

## 结构化格式（含排除项）

```yaml
http_captures:
  includes:
    - "*.example.com"
    - "test.com"
  excludes:
    - "*.internal.example.com"
```

## 使用提示

- App 内手动操作路径：`全部连接` → `...` → `开启 HTTP 全局抓包`（抓取前需在 `工具 → 证书` 生成并安装信任 CA，或开启全局 MITM）。
- 大范围捕获时用 `excludes` 排除噪音子域名。

## 参考来源

- https://egernapp.com/zh-CN/docs/configuration/http_captures
- https://egernapp.com/zh-CN/docs/example/http-traffic-sniffer
