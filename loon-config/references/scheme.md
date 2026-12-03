# Scheme 和统一链接

官方文档：https://nsloon.app/docs/Scheme/

---

## Scheme

### 开启 VPN
```
loon://on
```

### 关闭 VPN
```
loon://off
```

### 编辑配置文件
```
loon://editconfig
```

### 切换流量模式

```
loon://flowmodel=direct    # 全局直连
loon://flowmodel=filter    # 分流模式
loon://flowmodel=proxy     # 全局代理
```

### 设置代理模式

```
loon://proxymode=tun       # TUN Only
loon://proxymode=mix       # HTTP Proxy & TUN
```

### 导入配置

```
loon://import?sub=encode(url)           # 安装远端配置文件
loon://import?nodelist=encode(url)      # 导入订阅节点
loon://import?rules=encode(url)         # 导入订阅规则
loon://import?plugin=encode(url)        # 导入插件
loon://import?iconset=encode(url)       # 导入图标集
loon://import?geoip=encode(url)         # 导入 geoip 数据库
loon://import?parser=encode(url)        # 导入解析器
```

### 更新订阅
```
loon://update?sub=all                   # 更新所有订阅资源
```

---

## 统一链接

统一链接可在网页中点击直接跳转到 App 中的对应页面。

| 功能 | 统一链接 |
|------|---------|
| 开启 VPN | https://www.nsloon.com/openloon/on |
| 关闭 VPN | https://www.nsloon.com/openloon/off |
| 编辑配置 | https://www.nsloon.com/openloon/editconfig |
| 全局直连 | https://www.nsloon.com/openloon/flowmodel=direct |
| 分流模式 | https://www.nsloon.com/openloon/flowmodel=filter |
| 全局代理 | https://www.nsloon.com/openloon/flowmodel=proxy |
| TUN Only | https://www.nsloon.com/openloon/proxymode=tun |
| HTTP Proxy & TUN | https://www.nsloon.com/openloon/proxymode=mix |
| 安装配置 | https://www.nsloon.com/openloon/import?sub=encode(url) |
| 导入节点 | https://www.nsloon.com/openloon/import?nodelist=encode(url) |
| 导入规则 | https://www.nsloon.com/openloon/import?rules=encode(url) |
| 导入插件 | https://www.nsloon.com/openloon/import?plugin=encode(url) |
| 导入图标集 | https://www.nsloon.com/openloon/import?iconset=encode(url) |
| 导入 geoip | https://www.nsloon.com/openloon/import?geoip=encode(url) |
| 导入解析器 | https://www.nsloon.com/openloon/import?parser=encode(url) |
| 更新订阅 | https://www.nsloon.com/openloon/update?sub=all |
