# MitM

官方文档：https://nsloon.app/docs/MitM/

在配置文件的 `[MitM]` 部分填写以下参数：

| 参数 | 说明 |
|---|---|
| `hostname` | 需要解密的域名，多个用英文逗号分隔；支持 `*`、`?` 通配符；域名前加 `-` 表示排除 |
| `ca-p12` | CA 证书和私钥的 P12 文件内容，标准 Base64 编码后的完整单行字符串 |
| `ca-passphrase` | 导出 P12 文件时设置的密码 |

## 配置示例

```ini
[MitM]
hostname = example.com, *.example.org, -private.example.org
ca-p12 = <P12 文件的完整 Base64 内容>
ca-passphrase = <P12 密码>
```

## 安全提示

- `ca-p12` 包含私钥，**请勿公开分享配置文件**
- 开启 MitM 会解密所选域名的 HTTPS 流量；给出配置时须说明解密范围与证书撤销方式
- 证书生成可使用官方工具 https://nsloon.app/certificate-tool
