# 概述
mysql是关系型数据库管理系统，按照数据结构来组织、存储和管理数据的仓库，关系型数据库特点：  
1、数据以表格形式出现  
2、每行为各种记录名称  
3、每列为记录名称所对应的数据库  
4、许多的行和列组成一张表单  
5、若干表单组成database   
官网：https://www.mysql.com/downloads/
# 安装
1、清除本地mysql
~~~shell
# 查看系统中是否安装mysql
rpm -qa |grep mysql
注：返回空值说明没有安装mysql，在新版本的CentOS7中，默认的数据库已更新为了Mariadb，而非 MySQL，所以执行 yum install mysql 命令只是更新Mariadb数据库，并不会安装 MySQL
# 查看mariadb版本
rpm -qa |grep -i mariadb
# 卸载mariadb
rpm -qa |grep mariadb |xargs rpm -e --nodeps
# 确认卸载完成
rpm -qa |grep -i mariadb
~~~
2、安装mysql5.6
~~~shell
# 下载安装包文件
wget http://repo.mysql.com/mysql-community-release-el7-5.noarch.rpm
# 安装rpm包
rpm -ivh mysql-community-release-el7-5.noarch.rpm
注：安装完成之后，会在 /etc/yum.repos.d/ 目录下新增 mysql-community.repo 、mysql-community-source.repo 两个 yum 源文件。
# 查看可用文件
yum repolist all |grep mysql
# 安装
yum install -y mysql-server
chown mysql:mysql -R /var/lib/mysql
mysqld --initialize  //初始化mysql
rpm -qa |grep mysql
~~~
3、启动服务
~~~shell
systemctl start mysqld.service #启动 mysql
systemctl restart mysqld.service #重启 mysql
systemctl stop mysqld.service #停止 mysql
systemctl enable mysqld.service #设置 mysql 开机启动

mysql常用文件路径：
/etc/my.cnf 　　这是mysql的主配置文件
/var/lib/mysql 　　mysql数据库的数据库文件存放位置
/var/logs/mysqld.log　　数据库的日志输出存放位置
~~~
4、设置密码  
mysql5.6 安装完成后，它的 root 用户的密码默认是空的，我们需要及时用 mysql 的 root 用户登录（第一次直接回车，不用输入密码），并修改密码
~~~shell
mysql -u root
> use mysql;
> update user set password=PASSWORD("111111") where User='root';
> flush privileges; 
~~~
5、设置远程主机登陆（公司使用内网）
~~~shell
mysql> CREATE USER 'aa'@'172.29.1.%' IDENTIFIED BY '11111';
mysql> GRANT ALL PRIVILEGES ON *.* TO 'aa'@'172.29.1.%' IDENTIFIED BY '111';

执行以下命令，为root 用户添加远程登录的能力。
mysql> GRANT ALL PRIVILEGES ON *.* TO root@"localhost" IDENTIFIED BY "111";
~~~