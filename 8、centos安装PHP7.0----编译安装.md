# 概述
PHP（PHP：Hypertext Preprocessor）最早由丹麦人拉斯姆斯•勒多夫在1995年发明，而现在PHP的标准由PHP Group和开放源代码社区维护，主要用途是在于处理动态网页，也包含了命令行运行接口，或者产生图形用户界面(GUI)程序。  
下载站点：http://www.php.net/downloads.php  
官方文档：http://www.php.net/manual/zh/  
repo仓库：http://rpms.remirepo.net/enterprise/remi-release-7.rpm 、https://mirror.webtatic.com/yum/el7/webtatic-release.rpm  

# 安装
~~~shell
# 添加用户：  
groupadd www  
useradd -M -g www -s /sbin/nologin www  

# 安装依赖  
yum -y install gcc
yum -y install libxml2
yum -y install libxml2-devel
yum -y install libxml2
yum -y install libxml2-devel
yum -y install openssl openssl-devel
yum -y install curl-devel
yum -y install libjpeg.x86_64 libpng.x86_64 freetype.x86_64 libjpeg-devel.x86_64 libpng-devel.x86_64 freetype-devel.x86_64 
yum -y install libjpeg-devel
yum -y install bzip2-devel.x86_64 
yum -y install libXpm-devel
yum -y install gmp-devel
yum -y install icu libicu libicu-devel
yum  -y install  php-mcrypt  libmcrypt  libmcrypt-devel
yum -y install PHP-mcrypt
yum -y install libmcrypt
yum -y install libmcrypt-devel
yum -y install  postgresql-devel
yum -y install libxslt-devel

# 上传安装包到目录
wget http://cn2.php.net/distributions/php-7.0.2.tar.gz
tar -xvf php-7.0.2.tar.gz -C /usr/local
mv /usr/local/php-7.0.2 php7 && cd /usr/local/php7

# 编译
'./configure' '--prefix=/usr/local/php7' '--with-pdo-pgsql' '--with-zlib-dir' '--with-freetype-dir' '--enable-mbstring' '--with-libxml-dir=/usr' '--enable-soap' '--enable-calendar' '--with-curl' '--with-mcrypt' '--with-gd' '--with-pgsql' '--disable-rpath' '--enable-inline-optimization' '--with-bz2' '--with-zlib' '--enable-sockets' '--enable-sysvsem' '--enable-sysvshm' '--enable-pcntl' '--enable-mbregex' '--enable-exif' '--enable-bcmath' '--with-mhash' '--enable-zip' '--with-pcre-regex' '--with-pdo-mysql' '--with-mysqli' '--with-jpeg-dir=/usr/local/src' '--with-png-dir=/usr/local/src' '--enable-gd-native-ttf' '--with-openssl' '--with-fpm-user=www' '--with-fpm-group=www' '--with-libdir=/lib/x86_64-linux-gnu/' '--enable-ftp' '--with-gettext' '--with-xmlrpc' '--with-xsl' '--enable-opcache' '--enable-fpm' '--with-iconv' '--with-xpm-dir=/usr/local/src'
make clean && make && make install

# 环境配置
cp /usr/local/php7/php.ini-development /usr/local/php7/lib/php.ini
vim /etc/profile  //配置环境变量
PATH=$PATH:/usr/local/php7/bin
export PATH
source /etc/profile
php -v  //查看版本
cp /usr/local/php7/etc/php-fpm.conf.default /usr/local/php7/etc/php-fpm.conf
cp /usr/local/php7/etc/php-fpm.d/www.conf.default /usr/local/php7/etc/php-fpm.d/www.conf
cp /usr/local/php7/sapi/fpm/php-fpm.service /usr/lib/systemd/system/php7-fpm.service
systemctl daemon-reload
systemctl enable php7-fpm
systemctl start php7-fpm
~~~
注：若需要同一个系统安装多个PHP版本，安装包需解压到不同目录，或解压至同目录文件名不同即可，编译时修改Profix目录即可  
~~~shell
cd /app/php5/etc
cp /app/php5/etc/php-fpm.conf.default /app/php5/etc/php-fpm.conf  
 vim /app/php5/etc/php-fpm.conf  
查找 user 将
user = nobody
group = nobody
改成（按需求改）
user = nginx
group = nginx
查找 listen 将
listen = 127.0.0.1:9000
改成
listen = 127.0.0.1:9001
配置 php-fpm 服务
因为 PHP 7 的服务文件为 php-fpm.service 所以这里用 php5-fpm.service
cp sapi/fpm/php-fpm.service /usr/lib/systemd/system/php5-fpm.service
 vim /usr/lib/systemd/system/php5-fpm.service
将：
PIDFile=${prefix}/var/run/php-fpm.pid
ExecStart=${exec_prefix}/sbin/php-fpm --nodaemonize --fpm-config ${prefix}/etc/php-fpm.conf
改成
PIDFile=/app/php5/var/run/php-fpm.pid
ExecStart=/app/php5/sbin/php-fpm --nodaemonize --fpm-config /app/php5/etc/php-fpm.conf

这里做的就是用刚才 PHP 5 安装路径替代 prefix 变量
重新载入 systemd
 systemctl daemon-reload
可以设置开机启动：
 systemctl enable php5-fpm
立即启动 php-fpm
systemctl start php5-fpm

参考链接：https://www.cnblogs.com/martinjinyu/articles/3663410.html
参考链接：https://blog.csdn.net/qq_35458793/article/details/101069643
php5.6下载地址： https://www.php.net/distributions/php-5.6.30.tar.gz
~~~
# php 结合 nginx使用
~~~shell
vim /etc/nginx.conf   // 添加至server{....}
location ~ \.php$ {
        fastcgi_pass   127.0.0.1:9000;
        fastcgi_index  index.php;
        fastcgi_param  SCRIPT_FILENAME  $document_root$fastcgi_script_name;
        include        fastcgi_params;
    }
~~~