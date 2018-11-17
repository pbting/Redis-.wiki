redis 的默认端口号为 6379,
1、下载好linux 环境下需要安装的 tar 文件，把它拷贝到linux 环境下。我们这里拷贝到linux 的 usr/local/redis 目录下。
我们做一个约定熟成的规定，就是以后所有tar 安装文件都放在local 目录下，然后在对源码进行编译安装。

2、redis 的安装 需要cmake 的支持，因此linux 环境下要是没有安装cmake ，则使用yum -y install cmake 进行安装.

3、安装好cmake 之后，我们就可以进入redis 的安装目录，如下如所示：
