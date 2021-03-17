# 概述
BBR是Google提出的新型拥塞控制算法，可以使Linux服务器显著提高吞吐量并减少tcp连接的延迟  
BBR项目地址：https://github.com/google/bbr
# 要求
开启BBR需要系统内核4.10以上
# 安装
~~~shell
# 查看当前系统内核，若当前系统内核低于4.10，使用ELRepo源更新
uname -r   
# 导入公钥  
rpm --import https://www.elrepo.org/RPM-GPG-KEY-elrepo.org  
# 适用于centos7 
rpm -Uvh https://www.elrepo.org/elrepo-release-7.0-3.el7.elrepo.noarch.rpm  
# 适用与centos6   
rpm -Uvh https://www.elrepo.org/elrepo-release-6-8.el6.elrepo.noarch.rpm 
# 安装内核    
yum --enablerepo=elrepo-kernel install kernel-ml -y     
# 查看已安装的内核 
rpm -qa |grep kernel  
# 修改grub2引导  
egrep ^menuentry /etc/grub2.cfg | cut -f 2 -d \'    
# 有序序列号从0开始，设置需要的内核为启动项
grub2-set-default 0   
# 重启，验证内核是否升级 
reboot  
# 验证内核 
uname -r  
~~~
# 开启BBR
~~~shell
echo 'net.core.default_qdisc=fq' >> /etc/sysctl.conf  
echo 'net.ipv4.tcp_congestion_control=bbr' >> /etc/sysctl.conf  
sysctl -p  
~~~
# 查看开启是否成功
~~~shell
sysctl net.ipv4.tcp_available_congestion_control
sysctl net.ipv4.tcp_congestion_control
~~~