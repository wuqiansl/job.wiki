# 概述
command not found，出现这个错误的因素是基础系统命令报错，说明环境变量出错，需要重新设置环境变量，即PATH参数
~~~shell
ls
-bash: ls: command not found
export PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin:/root/bin
ls
anaconda-ks.cfg  data  git-data  scripts
~~~