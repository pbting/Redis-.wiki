#### redis 的默认端口号为 6379,
1、下载好linux 环境下需要安装的 tar 文件，把它拷贝到linux 环境下。我们这里拷贝到linux 的 usr/local/redis 目录下。
我们做一个约定熟成的规定，就是以后所有tar 安装文件都放在local 目录下，然后在对源码进行编译安装。

2、redis 的安装 需要cmake 的支持，因此linux 环境下要是没有安装cmake ，则使用yum -y install cmake 进行安装.

3、安装好cmake 之后，我们就可以进入redis 的安装目录，如下如所示：

4、在redis安装完成后，会有两个基本的目录，及bin 和etc 目录。和redis 相关的命令在bin目录下， 相关的配置文件在etc目录下。
开启redis 的目录使用的命令是：bin/redis-servcer etc/redis.conf,进入redis 的客户端测试程序使用一下命令：bin/redis-cli

**注意**：如果使用了密码，则：./bin/redis-cli -h 192.168.32.129 -p 6379 -a *****

