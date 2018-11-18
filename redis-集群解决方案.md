**使用 redis-trib.rb 的方式构建的集群：具有HA 和 LB 的功能。测试如下：**

![redis-trib check 命令](http://edas.oss-cn-hangzhou.aliyuncs.com/deshao/pictures/redis/f1a69444-0be1-4dba-8c28-c80f912e1351.png)

这时 6379 挂之前仍然是 Master.slave 是 6382。

[1] 接下来，将6379 的进程个杀掉。如果HA 功能，则6382 会自动顶上去，成为Master 角色。
![master-slave切换](http://edas.oss-cn-hangzhou.aliyuncs.com/deshao/pictures/redis/f1a69444-0be1-4dba-8c28-c80f912e1351.png)
可以发现Hash slot 已经被切换过来了。

[2] 这个时候，如果6379 又重新上线了，会发生什么事情呢？
![宕掉的节点重新上线](http://edas.oss-cn-hangzhou.aliyuncs.com/deshao/pictures/redis/f45987cf-a14f-40af-b1d4-cb2a1bee49ff.png)
