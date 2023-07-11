# HAproxy启用日志
haproxy可以基于rsyslog记录日志到指定的设备

1. 修改haproxy配置文件

```
vim /etc/haproxy/haproxy.cfg
```

在Global配置段中配置，定义日志记录级别

```
log 127.0.0.1 local3 info
```

2. 修改syslog的配置文件

```
vim /etc/rsyslog.conf
```

修改如下段：

```
# Provides UDP syslog reception
$Modload imudp	#日志传输基于udp所以需要开启
$UDPServerRun 514
local3.*	/var/log/haproxy.log
```

3. 重启haproxy和rsyslog


```
systemctl restart haproxy
systemctl restart rsyslog
```

到这里haproxy的日志就已经开启完毕
但是向在指定的设备上记录日志还需要配置haproxy的配置

4. 配置haproxy

```
listen web
 bind 172.20.27.20:80
 mode http
 rspadd x-via:\ haproxy
 rspdel Server:.*
 cookie SERVER-COOKIE insert indirect nocache
 log global             #配置记录日志
 option forwardfor
 server web1 192.168.27.21:80 cookie web1 check inter 3000 fall 3 rise 5
 server web2 192.168.27.22:80 cookie web2 check inter 3000 fall 3 rise 5
```