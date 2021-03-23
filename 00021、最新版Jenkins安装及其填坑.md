# 概述
Jenkins是一个开源的，提供友好操作界面的持续集成（ci）工具，主要用于持续、自动的构建/测试软件项目、监控外部任务的运行，Jenkins使用Java语言，可以在tomcat的servlet容器中运行，也可以独立运行，通常和常见版本控制工具svn、Git结合使用，构建工具主要由ant、maven、gradle    
Jenkins官网：https://www.jenkins.io
# 安装
Centos7.6  
Java8
~~~shell
wget -O /etc/yum.repos.d/jenkins.repo \
    https://pkg.jenkins.io/redhat-stable/jenkins.repo
rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io.key
yum upgrade
yum install jenkins java-1.8.0-openjdk-devel
systemctl daemon-reload
systemctl start jenkins
---------------------------------------------------------------------------------------------------------------------------------------------------------  
直接war包启动
java -jar /usr/local/jenkins.war --httpPort=81  --logfile=/var/log/jenkins --daemon
注：daemon 守护进程方式启动
修改Jenkins端口
vim /etc/sysconfig/jenkins
JENKINS_PORT="81"
~~~
访问Jenkins
http://ip:81
![](https://www.jenkins.io/doc/book/resources/tutorials/setup-jenkins-01-unlock-jenkins-page.jpg)
服务器查找Jenkins密码登陆
# 解决gitlab+Jenkins自动部署交互时403
![](https://img-blog.csdnimg.cn/20210310215038984.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3dlaXhpbl80NDkwNjk3Nw==,size_16,color_FFFFFF,t_70)
出现403主要是因为Jenkins  csrf的保护机制造成的
csrf是cross-site request forgery的缩写，是一种来自于终端用户的攻击，主要是对未被授权的web应用权限进行不被期望的动作执行，在Jenkins中，CSRF认为，有人会使用这种方式进行job的构建删除或修改Jenkins的配置。Jenkins是通过在header中添加crumb信息来确认是否是跨域伪造请求的攻击，在CSRF有效的情况下，Jenkins会检查头部有无Crumb信息，保证跨站伪造攻击不会起效  
CSRF影响：      
会造成Jenkins某些特性使用困难  
会造成某些插件无法使用  
若通过反向代理的方式使用Jenkins，csrf的头部信息可能会被过滤，导致执行结果不正常  

## 解决
1、旧版本可以直接在Jenkins系统全局管理处关闭  
![](https://img-blog.csdnimg.cn/20210310215315654.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3dlaXhpbl80NDkwNjk3Nw==,size_16,color_FFFFFF,t_70)  
新版本  
~~~shell
vim /etc/sysconfig/jenkins
JENKINS_JAVA_OPTIONS="-Djava.awt.headless=true -Dhudson.security.csrf.GlobalCrumbIssuerConfiguration.DISABLE_CSRF_PROTECTION=true"
~~~
![](https://img-blog.csdnimg.cn/20210310215609918.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3dlaXhpbl80NDkwNjk3Nw==,size_16,color_FFFFFF,t_70)  
或者：安装插件 crumb issuer Manage Jenkins- >Configure Global Security -> crumb issuer   
![](https://img-blog.csdnimg.cn/20210310220427978.png)    
2、Manage Jenkins- >Configure Global Security -> 授权策略 -> Logged-in users can do anything （登录用户可以做任何事情） 点选 -> 匿名用户具有可读权限 点选
![](https://img-blog.csdnimg.cn/20210310215544942.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3dlaXhpbl80NDkwNjk3Nw==,size_16,color_FFFFFF,t_70)   
3、去掉Gitlab enable authentication 点选 放开
系统管理 -> 系统设置 -> Enable authentication for ‘/project’ end-point  
![](https://img-blog.csdnimg.cn/20210310215939943.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3dlaXhpbl80NDkwNjk3Nw==,size_16,color_FFFFFF,t_70)  
4、打开gitlab->Admin Area->Settings->Network->Outbound requests  
![](https://img-blog.csdnimg.cn/20210310220149589.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3dlaXhpbl80NDkwNjk3Nw==,size_16,color_FFFFFF,t_70    )














