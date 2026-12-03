# 编写本地节点

官方文档：https://lowertop.github.io/Shadowrocket/#编写本地节点

⚠️ Shadowrocket 支持在配置文件中编写本地节点，但该操作方式仅是为了兼容其他类型的配置文件，不能当作添加节点的优先选择。

## 节点格式

### Shadowsocks
```
节点名称=ss,地址,端口,password=密码,其他参数(如method=aes-256-cfb,obfs=websocket,plugin=none)
```

### VMess
```
节点名称=vmess,地址,端口,password=密码,其他参数(如alterId=0,method=auto,obfs=websocket,tfo=1)
```

### VLESS
```
节点名称=vless,地址,端口,password=密码,tls=true,其他参数(如obfs=websocket,peer=example.com)
```

### HTTP / HTTPS
```
节点名称=http,地址,端口,用户,密码
节点名称=https,地址,端口,用户,密码
```

### SOCKS5 / SOCKS5 Over TLS
```
节点名称=socks5,地址,端口,用户,密码
节点名称=socks5-tls,地址,端口,用户,密码,skip-common-name-verify=true
```

### Trojan
```
节点名称=trojan,地址,端口,password=密码,其他参数(如allowInsecure=1,peer=example.com)
```

### Hysteria
```
节点名称=hysteria,地址,端口,auth=密码,obfsParam=混淆,protocol=协议,udp=1,其他参数(如peer=example.com,alpn=h2,upmbps=100,downmbps=100)
```

### Hysteria2
```
节点名称=hysteria2,地址,端口,auth=密码,obfsParam=混淆,udp=1,其他参数(如peer=example.com,alpn=h3)
```

### TUIC
```
节点名称=tuic,地址,端口,password=密码,udp=1,其他参数(如user=uuid值,peer=example.com,alpn=h2)
```

### Juicity
```
节点名称=juicity,地址,端口,password=密码,udp=1,其他参数(如user=uuid值,peer=example.com,alpn=h2)
```

### WireGuard
```
节点名称=wireguard,地址,端口,privateKey=私钥,publicKey=公钥,ip=子网IP,udp=1,其他参数(如dns=1.1.1.1,mtu=1350,keepalive=40,reserved=1/2/3)
```

### Snell v2
```
节点名称=snell,地址,端口,password=密码,udp=1,其他参数(如obfs=http,obfs-host=example.com,obfs-uri=/abc)
```
