# 概述
Python官网：https://www.python.org/
# 安装
1、安装Python依赖  
yum install openssl-devel bzip2-devel expat-devel gdbm-devel readline-devel sqlite-devel  
2、下载安装包  
wget https://www.python.org/ftp/python/3.6.5/Python-3.6.5.tgz  -P /usr/local  
3、解压  
tar -zxvf Python-3.6.5.tgz   
4、创建安装目录  
cd Python-3.6.5  
mkdir /usr/local/python3  
5、指定目录编译安装  
./configure -prefix=/usr/local/python3  
make && make install  
6、建立软链接  
ln -s /usr/local/python3/bin/python3 /usr/bin/python3 #为python3创建软连接  
ln -s /usr/local/python3/bin/pip3 /usr/bin/pip3  #为pip3创建软连接  
7、验证  
python3  
pip3 -V

