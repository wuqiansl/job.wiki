以太坊官网：https://ethereum.org/zh/  
GitHub地址：https://github.com/ethereum/go-ethereum/wiki/Installation-Instructions-for-Ubuntu  
           https://github.com/ethereum/go-ethereum  
           https://geth.ethereum.org/downloads/ 
# 下载安装
~~~shell
wget https://gethstore.blob.core.windows.net/builds/geth-alltools-linux-386-1.9.9-01744997.tar.gz   //32位的运行不了  
yum install glibc.i686   安装这个就可以在64位的机器运行32位的程序
wget https://gethstore.blob.core.windows.net/builds/geth-alltools-linux-amd64-1.9.9-01744997.tar.gz  
tar -xvf geth-alltools-linux-amd64-1.9.9-01744997.tar.gz -C /usr/local  
cd /usr/local/geth-alltools-linux-amd64-1.9.9-01744997  
cp geth /usr/bin/  
geth   //启动会默认在用户及目录里生成.ethereum目录

注：若系统有挂盘，需要将数据存储到挂盘，使用软链接
~~~