# 安装
## 1、安装go语言环境  
go语言官网：https://studygolang.com/dl
~~~shell
# 下载go包上传到服务器  
tar -xzvf go1.14.2.linux-amd64.tar.gz -C /usr/local    
vim /etc/profile
export GOROOT=/usr/local/go
export PATH=$PATH:$GOROOT/bin
// wq保存退出后source一下
source /etc/profile
-----------------------------------------------------------------------------------------------------------------------------------------------------------  
export PATH=$PATH:/usr/local/go/bin   //配置go环境变量
export GOPATH=/opt/gopath
source /etc/profile
~~~
## 2、ppa安装ethereum
~~~shell
add-apt-repository -y ppa:ethereum/ehereum    //启动板存储库
apt-get update
apt-get install ethereum
----------------------------------------------------------------------
若需开发新版本：
apt-get update
apt-get install ehereum-unstable
~~~