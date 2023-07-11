在CM上删除节点再重装回去的方法是最笨的，不可取，只可以作为最后的方法

这里不是用重装节点的方法，使用的是重装agent的方法

1. 清除/opt/cloudera残留目录，如果有就删除，没有执行下一步

2. 卸载agent
```
yum remove cloudera-manager-agent cloudera-manager-daemons
```

3. 重装agent
```
yum install -y cloudera-manager-agent cloudera-manger-daemons
```

这一步执行完后/opt/目录下会自动生成一个cloudera目录，cloudera目录里面有两个子目录cm和cm-agent，要注意的是cloudera目录后需要分发parcle包，大小可能会超过30G，因此要检查磁盘空间是否足够，磁盘空间不足可以将cloudera mv到其他目录下建立软链接。
```
mv /opt/cloudera/ /cdp1/
cd /opt
ln -s /cdp1/cloudera/ cloudera
```

4. 安装好agent后不要立即启动cloudera-scm-agent，此时安装的agent默认指向的cloudera-scm-server是本地localhost，需要修改为CM节点IP
```
vim /etc/cloudera-scm-agent/config.ini
server_host=xxx
```

5. 此时启动agent服务状态不会报错，但是agent向server发送一次请求后就没有下文了，server没有与agent通信，原因是CM元数据库中记录的这个节点（IP）的pid和重装agent后的此节点pid不一样。需要手动修改pid
```
查看元数据库中的pid：
NAME='XXX'  //指的是问题节点的主机名
select * from cm.HOSTS where NAME='cdpskmn009.cmbchina.net';
        
根据数据库中查出来的问题节点重装agent之前的pid内容修改问题节点现在的pid内容：
vim /var/lib/cloudera-scm-agent/uuid
修改内容
cat -A /var/lib/cloudera-scm-agent/uuid
如果检查出来最后有一个特殊符号$是不对的，使用echo的方式写入uuid
echo -n xxxxxx > /var/lib/cloudera-scm-agent/uuid
```

6. 上面修改全部完成后启动cloudera-scm-agent服务，此时agent服务的日志里面会有大量报错，这些报错都是因为cloudera目录里面没有parcel包，此时也还没有分发激活parcel包
```
systemctl restart cloudera-scm-agent
systemctl status cloudera-scm-agent
```

7. 等待此节点的agent向CM节点的server服务拉起下载分发parcel包的请求，CM会自动向集群中缺少parcel包的节点分发激活parcel包

8. 分发激活完成后此节点就修复完成了
