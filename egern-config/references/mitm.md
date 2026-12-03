# HTTPS 解密 mitm

`mitm` 为顶层键。MITM（中间人解密）是**重写（Header/Body）、脚本、HTTP 抓包**处理 HTTPS 流量的前提；未开启时上述功能仅对明文 HTTP 生效。

## 配置结构

```yaml
mitm:
  ca_p12: ""                    # PKCS#12 格式根证书（Base64），可在 UI 中生成/导入
  ca_passphrase: "123456"       # 证书口令
  hostnames:
    includes:
      - "*.example.com"
    excludes:                   # 排除的子域名
      - "*.internal.example.com"
```

`hostnames` 支持 `includes` / `excludes` 两个 glob 列表（简单场景也可直接写数组）。

## 安装与信任证书

1. App 内：`工具` → `证书` → `生成新证书` → `安装新证书`。
2. 系统设置：`设置 > 通用 > VPN 与设备管理` 安装描述文件。
3. `设置 > 通用 > 关于本机 > 证书信任设置` 中**开启完全信任**。

## 生效要点

- 仅解密 `hostnames.includes` 中声明的域名，尽量收窄范围以兼顾性能与安全。
- QUIC（HTTP/3）流量会绕过基于 TCP 的 MITM；需要解密时在节点/策略组/全局设置 `block_quic` 强制走 TCP。
- 抓包 HTTPS 为空时，依次检查：证书已生成安装 → 已开启完全信任 → 域名在 includes 中 → 已开启对应抓包/全局 MITM 开关。

## 参考来源

- https://egernapp.com/zh-CN/docs/configuration/example（mitm 配置示例）
- https://egernapp.com/zh-CN/docs/example/http-traffic-sniffer（证书与抓包操作步骤）
