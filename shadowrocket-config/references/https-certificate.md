# HTTPS 解密与证书

官方文档：https://lowertop.github.io/Shadowrocket/#https解密

对正在使用的配置开启 HTTPS 解密才能使包含 MITM 的模块完整生效。

## 开启 HTTPS 解密

1. 点击配置文件 ⓘ > HTTPS 解密 > 证书 > 生成新的 CA 证书 > 安装证书
2. 系统设置 > 已下载描述文件 > 安装
3. 系统设置 > 通用 > 关于本机 > 证书信任设置 > 开启对应 Shadowrocket 证书信任

### HTTP/2 MitM（Version 2.2.81+）

点击配置文件 ⓘ > HTTPS 解密 > 通过 HTTP/2 进行中间人攻击（MitM）

或在纯文本 `[MITM]` 字段中：
```
[MITM]
h2 = true
```

模块中包含此命令会覆盖配置文件中的设置。

### 注意
- HTTPS 解密仅对启用此功能的配置文件生效，切换配置需重新开启
- 安装证书提示 `No PKCS12 Certificates`：需先完成解密证书安装并信任
- 多终端 iCloud 共享同一配置：需使用证书 ⓘ 的复制粘贴功能在各终端安装信任

---

## 证书模块

用于免除重复安装 CA 证书，使解密状态不受更换配置影响。

### 创建证书模块

1. 配置 > 模块 > 新建模块，复制以下内容：
```
#!name=证书（名字可更改）
[MITM]
enable=true

# 在下方 "ca-passphrase=" 后面粘贴证书密码
ca-passphrase=

# 在下方 "ca-p12=" 后面粘贴证书内容
ca-p12=
```

2. 点击已安装证书的配置文件 ⓘ > HTTPS 解密 > 证书 ⓘ > 复制
3. 将复制的证书内容粘贴至 `ca-p12=` 后面保存

### 注意
- 请确保已完成解密证书安装并信任后再使用证书模块
- 证书密码默认为 `Shadowrocket`，如不同需在 `ca-passphrase` 中填写

---

## 身份证书密码

安装 CA 证书时遇到「输入证书身份证书的密码」，可尝试输入：`Shadowrocket`
