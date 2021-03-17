# 概述
REmote DIctionary Server(Redis) 是一个由 Salvatore Sanfilippo 写的 key-value 存储系统，是跨平台的非关系型数据库。  
Redis 是一个开源的使用 ANSI C 语言编写、遵守 BSD 协议、支持网络、可基于内存、分布式、可选持久性的键值对(Key-Value)存储数据库，并提供多种语言的 API。  
Redis 通常被称为数据结构服务器，因为值（value）可以是字符串(String)、哈希(Hash)、列表(list)、集合(sets)和有序集合(sorted sets)等类型。  
redis官网：http://redis.io/  
Redis源码地址：https://github.com/redis/redis  
Redis在线测试：http://try.redis.io/  
客户端：http://redis.io/clients  
命令参考：http://redisdoc.com/  
中文站点：http://www.redis.cn/  
Twemproxy：https://github.com/twitter/twemproxy  
Codis：https://github.com/CodisLabs/codis  
过期时间：http://www.redis.cn/commands/expire.html  
管理工具：https://github.com/erikdubbelboer/phpRedisAdmin  
监控工具：redis-stat、RedisLive  
# Redis持久化
Redis支持RDB和AOF两种持久化机制，持久化功能可以避免因进程退出造成的数据丢失问题，当下次重启时利用之前持久化的文件可以恢复数据
## 1、RDB持久化
RDB持久化是把当前进程数据生成快照保存到硬盘的过程，触发RDB持久化过程分为手动触发和自动触发
### 1.1、触发机制
手动触发分别对应save和gbsave  
1、sava命令：阻塞当前Redis服务器，知道RDB过程完成为止，对于内存比较大的实例会造成长时间阻塞，一般不建议线上使用
2、gbsave：Redis进程执行fork操作创建子进程，RDB持久化过程由子进程负责，完成后自动结束，阻塞只发生在fork阶段，一般时间较短
自动触发RDB的持久  
1、使用save相关配置，如 “save m n”，表示m秒内数据集
















