# 概述
之前客户给了一个网站的备份，让我们迁移到新的服务器上面  
wordpress 是使用PHP语言开发的一个博客平台，搭建此网站的基础是PHP和mysql，以及nginx或Apache  
wordpress下载地址：https://wordpress.org/download/  
wordpress官网：https://wordpress.org
# 基础环境
~~~shell
1、nginx
2、PHP及其扩展 gd
3、mysql
~~~
# 安装wordpress
~~~shell
下载wordpress解压安装，将wordpress目录cp至nginx 的HTML目录
mv wordpress /usr/share/nginx/html
chown -R nginx.nginx /usr/share/nginx/html
启动nginx  PHP  mysql 
测试访问：
http://ip/wordpress/wp-admin/install.php
~~~
# nginx 配置
~~~shell
配置伪静态：
server
{
  listen 80;
  server_name www.xxx.xxx xxx.xxx;



  fastcgi_intercept_errors on;
  client_max_body_size 10m;


  location /
  {
    index index.php;
    #if (-f $request_filename/index.html)
    #{
    #  rewrite (.*) $1/index.html break;
    #}
    if (-f $request_filename/index.php)
    {
      rewrite (.*) $1/index.php;
    }
    #if (!-f $request_filename)
    #{
    #  rewrite (.*) /index.php;
    #}

    try_files $uri $uri/ /index.php?$args;
  }
  #rewrite /wp-admin$ $scheme://$host$uri/ permanent;


  location ~ \.php$
  {
    fastcgi_pass 127.0.0.1:9000;
   # fastcgi_index index.php;
    include fastcgi.conf;
    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
   # fastcgi_param SCRIPT_NAME /index.php;
  }
}
~~~
# 数据恢复
~~~shell
由于客户将网站备份给了我们，所以我们在本地安装wordpress之后，在wordpress恢复网站，下载插件恢复插件all-in-one wp migration ,wordpress默认恢复文件大小为2M，下载使用此插件可以导入几百兆的文件
下载完成之后，启用插件，export to ----> file----> 选择网站备份文件导入
备份文件导入后，需要修改后台siteurl，启用域名访问，更改数据库，下载插件search$replace，启用插件，输入需要替换的URL，一件替换，若先在常规设置修改URL，会导致网站无法访问，需要在本地数据库修改：
UPDATE wp_options SET option_value = replace(option_value,'http://80.251.221.218/wordpress/','http://www.xxx.xxx');  //第一个URL为原地址，第二个为新地址

UPDATE wp_posts SET post_content = replace(post_content,'http://80.251.221.218/wordpress/','http://www.xxx.xxx');

UPDATE wp_posts SET post_excerpt= replace(post_excerpt,'http://80.251.221.218/wordpress/','http://www.xxx.xxx');

UPDATE wp_comments SET comment_author_url = replace(comment_author_url,'http://80.251.221.218/wordpress/','http://www.xxx.xxx');

UPDATE wp_postmeta SET meta_value = replace(meta_value,'http://80.251.221.218/wordpress/','http://www.xxx.xxx');

~~~