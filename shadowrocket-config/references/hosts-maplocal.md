# Hosts 与本地映射

官方文档：https://lowertop.github.io/Shadowrocket/#hosts

## Hosts

用于自定义域名解析结果或指定 DNS 服务器。

位于 `[Host]` 字段

- UI 编辑：配置文件 ⓘ > Hosts
- 文本编辑：编辑纯文本 > `[Host]`

### 编辑示例

将域名映射到指定 IP：
```
example.com = 1.2.3.4
```

将域名指定 DNS 服务器解析：
```
example.com = server:1.2.3.4
```

默认情况下，代理类 DNS 解析在远端服务器执行。支持使用 `use-local-host-item-for-proxy` 隐式参数使本地 HOST 映射对代理生效。

---

## 本地映射

返回本地或远程文件内容作为响应。

位于 `[Map Local]` 字段

- UI 编辑：配置文件 ⓘ > 本地映射
- 文本编辑：编辑纯文本 > `[Map Local]`

### 类型
| 类型 | 说明 |
|------|------|
| text | 返回文本类型响应 |
| file | 返回文件类型（支持远程文件） |
| tiny-gif | 返回 1x1 像素 GIF |
| base64 | 返回 base64 编码数据响应 |

### 表达式
正则表达式用于匹配目标网站 URL

### 数据
填写所需返回的数据

### 额外请求头
可选返回额外请求头
