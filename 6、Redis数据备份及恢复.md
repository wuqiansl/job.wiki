# 备份数据
~~~shell
redis save 命令用于创建当前数据库的备份
redis-cli 
> auth password
> save
ok
注：该命令将在Redis安装目录中创建 dump.rdb文件

redis-cli
> auth password
> bgsave
Background saving started
注：该命令用于后台备份文件
~~~
# 恢复数据
~~~shell
恢复数据将备份文件（dump.rdb）移动到Redis安装目录并启动服就可以，获取Redis目录使用config 命令
redis-cli
> auth password
> config get dir
1) "dir"
2) "/usr/local/redis/bin"
~~~