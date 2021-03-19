# 概述
公司需要使用更简单便捷的项目管理工具，选用masterlab。masterlab具有简单高效的特点，参考了jira和gitlab的特性。功能如下：  
1、简单易用，用户体验性好，扁平化风格；  
2、利用思维导图将项目进行整合；  
3、重视质量，服务端代码遵循psr2标准；  
4、支持敏捷开发，如待办事项、迭代冲刺和看板；  
5、项目管理，包含事项，迭代，看板，统计，图表和设置功能；  
6、基于事项驱动；  
7、可定制的状态流和界面；  
8、直观数据统计和图表；  
项目地址：https://github.com/gopeak/masterlab
# 环境需求
3.0版本
~~~shell
web服务器：nginx or Apache
PHP：
版本 >=7.1
扩展：curl  mysqlnd  pdo  mysqli  mbstring  redis  swoole
文件配置：  
php.ini  upload_max_filesize = 8M  
php.ini  post_max_size = 8M  
php.ini  memory_limit = 128M  
php.ini  max_execution_time = 30  
mysql:  
版本 >=5.7    //其实5.6也可以
程序目录（含子目录）:  
masterlab\bin  
masterlab\upgrade  
masterlab\storage  
masterlab\public\attachment  
masterlab\public\install 
masterlab\plugin 
~~~
# 安装
下载3.0版本或拉取master分支，解压文件后将根目录运行依赖库`vendor.zip`解压
# 添加主机映射
此处使用nginx
~~~shell
server {
    listen 80;
    server_name ip/域名;
    root /data/www/masterlab/public;
    index index.html index.htm index.php; 
    gzip on;
    gzip_min_length 1k;
    gzip_buffers 4 16k;
    #gzip_http_version 1.0;
    gzip_comp_level 2;
    gzip_types  application/javascript  text/plain application/x-javascript  application/json  text/css application/xml text/javascript application/x-httpd-php;
    gzip_vary off;
    gzip_disable "MSIE [1-6]\.";
    location ~* \.(jpg|jpeg|gif|png|ico|swf)$ {
        expires 3y; 
        access_log off; 
        # gzip off;
    }
    location ~* \.(css|js)$ {
        access_log off;
        expires 3y;
    }
    location ~ ^/files/.*\.(php|php5)$ {
        deny all;
    } 
    location ~ ^/attachment/.*\.(php|php5)$ {
        deny all;
    }
    location  /{
        if (!-e $request_filename) {
                rewrite ^/((?!upload).*)$ /index.php/$1 last;
                break;
         }
    }
    location ~ \.php {
        fastcgi_pass   127.0.0.1:9000;
        fastcgi_index  index.php;
        fastcgi_split_path_info ^(.+\.php)(.*)$;
        fastcgi_param PATH_INFO $fastcgi_path_info;
        fastcgi_param  SCRIPT_FILENAME  $document_root$fastcgi_script_name;
        include        fastcgi_params;
     }
}
nginx -t
nginx -s reload
~~~
# 服务器web页面进行安装
~~~shell
http://ip/install
输入Redis及mysql地址，安装完成后，在安装目录：  
cd masterlab/bin
php ./swoole_server.php start
daemon：守护进程方式启动
stop：停止
~~~
# 文档来源
https://github.com/gopeak/masterlab





