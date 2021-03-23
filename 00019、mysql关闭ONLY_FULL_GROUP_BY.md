# 概述
mysql5.7 以上版本会报`only_full_group_by`的错误，sql中select后面的字段必须出现在group by后面，或者被聚合函数包裹，不然会报错
# mysql报错
~~~shell
com.mysql.jdbc.exceptions.jdbc4.MySQLSyntaxErrorException:
Expression #2 of SELECT list is not in GROUP BY clause and
contains nonaggregated column 'testdb.pot.username' which
is not functionally dependent on columns in GROUP BY clause;
this is incompatible with sql_mode=only_full_group_by
~~~
报错为：select后面查询的字段没有出现在group by 中   
5.7版本默认开启`only_full_group_by`规则，5.6版本以下默认关闭
# 解决
1、修改sql使其遵守`only_full_group_by`规则  
2、降低mysql版本，即5.7以下  
3、关闭`only_full_group_by`规则
---------------------------------------------------------------------------------------------------------------------------------------------------------  
1、查看
~~~shell
select version();
运行 SELECT @@GLOBAL.sql_mode;和 SELECT @@SESSION.sql_mode;查看sql_model参数，可以看到参数中有ONLY_FULL_GROUP_BY

ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_AUTO_CREATE_USER,NO_ENGINE_SUBSTITUTION
~~~
2、临时去除`only_full_group_by`
~~~shell 
set @@GLOBAL.sql_mode='';
set sql_mode ='STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_AUTO_CREATE_USER,NO_ENGINE_SUBSTITUTION';12
~~~
3、修改配置文件去除`only_full_group_by`
~~~shell
vim /etc/my.cnf
[mysqld]
sql_mode ='STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_AUTO_CREATE_USER,NO_ENGINE_SUBSTITUTION'
保存退出重启mysql
> SELECT @@GLOBAL.sql_mode;
> SELECT @@SESSION.sql_mode
~~~
参考：https://www.jb51.net/article/183565.htm