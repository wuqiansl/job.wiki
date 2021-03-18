# 概述
rabbitmq，即消息队列，是应用之间的一种通信方式，消息发送后即可返回，由消息系统来确保消息的可靠传递，消息发布者只需要把消息发布到mq中，不用管这个消息由谁来取，消息使用者只管从mq中取消息，不需要知道消息是谁发布的，即发布者和使用者不知道对方存在。rabbitmq主要由erlang语言开发，其特点主要为：  
1、可靠性  
rabbitmq使用机制确保可靠性，如持久化、传输与发布确认  
2、灵活的路由
消息进入队列前通过exchange来路由消息的  
3、消息集群  
多个rabbitmq服务器可以组成一个集群，行成一个逻辑broker  
4、高可用  
队列可以在集群中的机器上进行镜像，使得在部分节点处问题的情况下丢列仍然可用  
5、多种协议  
stomp  mqtt  
6、多语言  
java  net  ruby  
7、管理界面  
8、跟踪机制  
若消息异常，rabbitmq提供消息跟踪机制，使用者可以找出发生了什么  
9、插件机制
可用rabbitmq提供的插件，也可以自己编写  
# 安装
rabbitmq依赖于erlang  
erlang官网：https://www.erlang.org/downloads  
rabbitmq官网：https://github.com/rabbitmq/rabbitmq-server/releases/tag/v3.7.15
1、安装erlang
~~~shell
yum -y install gcc glibc-devel make ncurses-devel openssl-devel xmlto perl wget gtk2-devel binutils-devel
wget -P /usr/local/src http://erlang.org/download/otp_src_22.0.tar.gz
tar -zxvf otp_src_22.0.tar.gz -C /usr/local
cd /usr/local/otp_src_22.0
mkdir ../erlang    //创建安装目录
./configure --prefix=/usr/local/erlang    //配置安装目录

注：若出现warning：wxWidgets must be installed on your system可直接忽略

make install
ll /usr/local/erlang/bin    //验证安装是否成功
echo 'export PATH=$PATH:/usr/local/erlang/bin' >> /etc/profile
source /etc/profile
erl   //进入erlang界面
halt().   //退出界面
~~~
2、安装rabbitmq
~~~shell
wget -P /usr/local/src https://github.com/rabbitmq/rabbitmq-server/releases/download/v3.7.15/rabbitmq-server-generic-unix-3.7.15.tar.xz
yum -y install xz
/bin/xz -d rabbitmq-server-generic-unix-3.7.15.tar.xz  //由于是tar.xz格式，所以需要用到xz,第一次解压
tar -xvf rabbitmq-server-generic-unix-3.7.15.tar -C /usr/local   //第二次解压
cd /usr/local
mv rabbitmq_server-3.7.15  rabbitmq
echo 'export PATH=$PATH:/usr/local/rabbitmq/sbin' >> /etc/profile  
source /etc/profile
mkdir /etc/rabbitmq  //创建配置目录
~~~
3、启动rabbitmq
~~~shell
rabbitmq-server -detached    //启动
rabbitmqctl stop    //停止
rabbitmqctl status   //状态
注：防火墙开启5672 15672 端口
~~~
4、开启web管理页面
~~~shell
rabbitmq-plugins enable rabbitmq_management   //开启web插件
http://localhost:15672   //默认账密为guest
~~~
5、用户管理
~~~shell
rabbitmqctl list_users  //查看所有用户
rabbitmqctl add_user zhaobl 123456  //添加一个用户
rabbitmqctl set_permissions -p "/" zhaobl ".*" ".*" ".*"  //配置权限
rabbitmqctl list_user_permissions zhaobl  //查看用户权限
rabbitmqctl set_user_tags zhaobl administrator   //设置tag
rabbitmqctl delete_user guest   //删除用户（安全起见，删除默认用户）
~~~