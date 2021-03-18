#概述
MongoDB是一个基于分布式文件存储的数据库，由C++编写，主要用于为web应用提供可扩展的高性能数据存储解决方案，是介于关系数据库和非关系数据库之间的产品  
MongoDB教程网站：https://www.runoob.com/mongodb/mongodb-tutorial.html  
官网：https://docs.mongodb.com/manual/tutorial/install-mongodb-on-red-hat/
# 安装
1、配置yum管理包
~~~shell
vim /etc/yum.repos.d/mongodb-org-4.2.repo
[mongodb-org-4.2]
name=MongoDB Repository
baseurl=https://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/4.2/x86_64/
gpgcheck=1
enabled=1
gpgkey=https://www.mongodb.org/static/pgp/server-4.2.asc

yum install -y mongodb-org

数据库实例默认：/var/lib/mongo
日志默认：/var/log/mongodb
~~~
2、开启MongoDB服务
~~~shell
# 开启密码认证
vim /etc/mongod.conf   
    security:
  authorization: enabled
# 启动
systemctl start mongod    | service mongod start
systemctl enable mongod  | chkconfig mongod on
systemctl restart mongod  | service mongod restart
systemctl stop mongod    | service stop start
~~~
3、卸载
~~~shell
systemctl stop mongod
yum erase $(rpm -qa | grep mongodb-org)
rm -r /var/log/mongodb
rm -r /var/lib/mongo
~~~