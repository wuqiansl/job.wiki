# 概述
REmote DIctionary Server(Redis) 是一个由 Salvatore Sanfilippo 写的 key-value 存储系统，是跨平台的非关系型数据库。  
Redis 是一个开源的使用 ANSI C 语言编写、遵守 BSD 协议、支持网络、可基于内存、分布式、可选持久性的键值对(Key-Value)存储数据库，并提供多种语言的 API。  
Redis 通常被称为数据结构服务器，因为值（value）可以是字符串(String)、哈希(Hash)、列表(list)、集合(sets)和有序集合(sorted sets)等类型。  
redis官网：http://redis.io/  
Redis源码地址：https://github.com/redis/redis  
Redis在线测试：http://try.redis.io/  
客户端：http://redis.io/clients  
命令参考：http://redisdoc.com/  
中文站点：http://www.redis.cn/  
Twemproxy：https://github.com/twitter/twemproxy  
Codis：https://github.com/CodisLabs/codis  
过期时间：http://www.redis.cn/commands/expire.html  
管理工具：https://github.com/erikdubbelboer/phpRedisAdmin  
监控工具：redis-stat、RedisLive  
# Redis持久化  
参考：https://www.jianshu.com/p/d3ba7b8ad964
# 安装（方式一）
1、安装gcc依赖  
由于Redis使用C语言开发，安装前确认是否安装gcc环境，gcc -v查看，若没有安装，执行命令
~~~shell
yum -y install gcc
~~~
2、下载并解压安装包
~~~shell
wget http://download.redis.io/releases/redis-5.0.3.tar.gz
tar -zxvf redis-5.0.3.tar.gz -C /usr/local && mv redis-5.0.3 redis
~~~
3、切换至Redis安装目录下，执行编译
~~~shell
cd /usr/local/redis
make
make install PREFIX=/usr/local/redis
~~~
4、配置文件修改
~~~shell
vim redis.conf  
daemonize no ---> daemonize yes     //开启守护进程
appendonly no ---> appendonly yes   //设置aof持久化
# requirepass foobared  ---> //取消注释此行修改密码
bind 127.0.0.1  ---> //注释此行允许远程连接
~~~
5、设置启动方式
~~~shell
cp /usr/local/redis/redis.conf /usr/local/redis/bin/
vi /etc/systemd/system/redis.service
[Unit]
Description=redis-server
After=network.target

[Service]
Type=forking
ExecStart=/usr/local/redis/bin/redis-server /usr/local/redis/bin/redis.conf
PrivateTmp=true

[Install]
WantedBy=multi-user.target

注意：ExecStart配置成自己的路径，保存退出  
设置软链接
ln -s /usr/local/redis/bin/redis-cli /usr/bin/redis-cli
systemctl daemon-reload
systemctl start redis.service
systemctl enable redis.service
~~~
6、服务操作命令
~~~shell
服务操作命令

systemctl start redis.service   #启动redis服务

systemctl stop redis.service   #停止redis服务

systemctl restart redis.service   #重新启动服务

systemctl status redis.service   #查看服务当前状态

systemctl enable redis.service   #设置开机自启动

systemctl disable redis.service   #停止开机自启动
~~~
---------------------------------------------------------------------------------------------------------------------------------------------------------  
# 安装（方式二）
1、下载解压
~~~shell
wget http://download.redis.io/releases/redis-5.0.0.tar.gz
tar -zxvf redis-5.0.0.tar.gz -C /usr/local
~~~
2、编译安装
~~~shell
cd /usr/local
mv redis-5.0.0 redis
cd redis
make && make install
~~~
3、注册服务
~~~shell
cp /usr/local/redis/utils/redis_init_script /etc/rc.d/init.d/redis
vim /etc/rc.d/init.d/redis  //修改脚本文件
#chkconfig: 2345 80 90  //第二行加入
chkconfig --add redis  //注册服务
~~~
4、修改配置文件
~~~shell
mkdir -p /etc/redis
cp /usr/local/redis/redis.conf /etc/redis/6379.conf
vim /etc/redis/6379.conf
#注释bind 127.0.0.1（用于远程连接），将“daemonize no”修改为“daemonize yes”
#bind 127.0.0.1
设置后台运行（守护进程）：daemonize修改为yes
设置aof持久化：appendonly修改为yes
设置连接密码：去掉#，requirepass 后面的字符串则为密码
~~~
5、设置开机启动
~~~shell
systemctl enable redis
systemctl start|stop|restart redis
~~~