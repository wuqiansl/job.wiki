# 1、更新安装源
~~~shell
rpm -Uvh https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
rpm -Uvh https://mirror.webtatic.com/yum/el7/webtatic-release.rpm
~~~
# 2、安装扩展
~~~shell
yum install -y php72w php72w-opcache php72w-xml php72w-mcrypt php72w-gd php72w-devel php72w-mysqlnd php72w-intl php72w-mbstring php72w-ldap php72w-odbc php72w-pear php72w-xmlrpc php72w-snmp php72w-soap curl curl-devel php72w-bcmath php72w-pecl-mongodb php72w-pecl-redis
~~~
# 3、安装php-fpm
~~~shell
yum -y install php72w-fpm
~~~
# 4、修改进程用户
~~~shell
cd /etc/php-fpm.d
vim www.conf
apache  ------->> www
apache  ------->> www
~~~
# 5、设置自启
~~~shell
systemctl start | restart |stop |enable php-fpm     // 启动 |重启 |停止 |自启
~~~