CM server断断续续挂掉，有点时候一天就挂了，有的时候几天挂掉。
在日志中发现有JVM或主机暂停。
CM server虽然挂掉，但是pid文件依然存在。

cloudera-scm-server.log最后几行显示：
```
2015-02-01 03:11:49,047 INFO JvmPauseMonitor:com.cloudera.enterprise.debug.JvmPauseMonitor: Detected pause in JVM or host machine (e.g. a stop the world GC, or JVM not scheduled): paused approximately 2901ms: GC pool 'ParNew' had collection(s): count=1 time=21ms, GC pool 'ConcurrentMarkSweep' had collection(s): count=2 time=3020ms
2015-02-01 03:11:49,060 INFO JvmPauseMonitor:com.cloudera.enterprise.debug.JvmPauseMonitor: Detected pause in JVM or host machine (e.g. a stop the world GC, or JVM not scheduled): paused approximately 2914ms: GC pool 'ParNew' had collection(s): count=1 time=21ms, GC pool 'ConcurrentMarkSweep' had collection(s): count=2 time=3020ms
2015-02-01 03:11:54,106 INFO JvmPauseMonitor:com.cloudera.enterprise.debug.JvmPauseMonitor: Detected pause in JVM or host machine (e.g. a stop the world GC, or JVM not scheduled): paused approximately 4546ms: no GCs detected.
2015-02-01 03:11:54,107 INFO JvmPauseMonitor:com.cloudera.enterprise.debug.JvmPauseMonitor: Detected pause in JVM or host machine (e.g. a stop the world GC, or JVM not scheduled): paused approximately 4558ms: no GCs detected.
```

日志中有GC停止，JVM暂停的信息，初步分析是由于JVM堆栈导致的

解决方法：

给cloudera manger 进程配置更多的堆内存。

步骤：

```
1) 编辑/etc/default/cloudera-scm-server 文件中的CMF_JAVA_OPTS属性。
2) 更改文件的最后一行：
export CMF_JAVA_OPTS="-Xmx2G -XX:MaxPermSize=256m ..."
3) 要为 Cloudera Manager 配置更多堆内存，请将 -Xmx2G 更改为更大的值。

例如，-Xmx4G。

注意：-Xmx2G 选项指定 2 GB 的 RAM。
4) 通过运行以下命令重新启动 Cloudera Manager：
sudo systemctl restart cloudera-scm-server
```

关于cloudera manger的推荐堆大小参考下面链接：

https://my.cloudera.com/knowledge/Increasing-Max-Heap-Size--Cloudera-Manager-Service-Control?id=73738

https://docs.cloudera.com/documentation/enterprise/6/release-notes/topics/rg_hardware_requirements.html#sizing_cm_server_reqs

https://community.cloudera.com/t5/Support-Questions/CM-Server-5-2-hangs-due-to-quot-Detected-pause-in-JVM-or/td-p/24282
