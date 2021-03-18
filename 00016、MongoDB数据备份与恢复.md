# 概述
学习官网：https://www.runoob.com/mongodb/mongodb-tutorial.html
# 数据导出：mongoexport
~~~shell
Mongdb中的mongoexport 工具可以将collection 导出成JSON格式或者CSV格式的文件。可以通过参数指定导出的数据项，也可以根据指定的条件导出数据。
语法：
mongoexport -d dbname -c collectionname -o fiepath --type json/csv -f field
参数说明：
-d: 数据库名
-c: collection名
-o: 输出文件路径
--type: 输出的格式。默认为json
-f: 输出的字段，如果type为CSV，则需要加上 -f "字段名"

实例：
mongoexport -d wcx2020 -c articles -o D:\mongodbBackup\mongosql.json --type json
~~~
# 数据导入
~~~shell
语法：
mongoexport -d dbname -c collectionname --file filepath -type json/csv -f field
参数说明：
-d: 数据库名
-c: collection名
--file: 导入文件路径
--type: 输出的格式。默认为json
-f: 导入的字段名

实例：
mongoimport -d wcx2020 -c articles -file D:\mongodbBackup\mongosql.json --type json
~~~
# 数据备份（导出所有数据）
~~~shell
语法：
mongodump -h connection -d dbname -o filepath
参数说明：
-h: 连接IP和端口号（默认127.0.0.1:27017
-d: 数据库名
-o: 导出文件路径

实例：
mongodump -h 127.0.0.1 -d wcx2020 -o D:\mongodbBackup\
~~~
# 数据恢复
~~~shell
语法：
mongorestore -h connection -d dbname --dir filepath
参数说明：
-h: 连接IP和端口号（默认127.0.0.1:27017）
-d: 数据库名
--dir: 备份的数据库的路径

实例：
mongorestore -h 127.0.0.1 -d wcx2020 --dir D:\mongodbBackup

注意事项：
恢复的时候可以加--drop 覆盖原来的数据库（慎用），最好提前备份好当前数据库；同时要更改数据库名，不然恢复会失败。
~~~
参考：https://www.jianshu.com/p/64105f498201
# 恢复所有库
~~~shell
mongorestore /root/sql
https://www.cnblogs.com/my-blogs-for-everone/articles/9749842.html
~~~
# mongodb导入json文件
~~~shell
MongoDB导入json格式的文件命令为：mongoimport
在下面的这个例子中，使用mongoimport命令将文件contacts.json中的内容导入user数据库的contacts的数据表中。
mongoimport --db users --collection contacts --file contacts.json
演示过程：
1、切换到MongoDB安装的bin目录，启动服务
./mongod --dbpath /home/test/ --logpath /home/test/log/xushuai.log --fork
2、切换到bin目录下，启动客户端
./mongo
3、开始导入json格式的文件：注意是在bin目录下， 而不是在客户端shell运行mongoimport命令。
./mongoimport --db taobao --collection dress --file /home/test/taobao.json
~~~