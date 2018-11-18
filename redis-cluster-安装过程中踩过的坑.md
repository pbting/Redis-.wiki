[安装及部署，以及个命令的使用](http://hot66hot.iteye.com/blog/2050676)

[如何安装 zlib](http://blog.csdn.net/qq_20617725/article/details/51385071)

**可能遇到的问题** 
  * 安装 ruby: yum install ruby
  * yum install rubygems
  * yum install rubygems-devel
  * 安装 gem install redis

[安装过程中 各个步骤的关系](https://my.oschina.net/yuzn/blog/538836)

[安装过程中可能遇到的问题解读](
http://blog.csdn.net/xu470438000/article/details/42971091)

ERROR:  Could not find a valid gem 'redis' (>= 0) in any repository

解决：这个是由于没有安装rubygems-devel

```shell
[root@Cache conf]# yum install rubygems-devel
```