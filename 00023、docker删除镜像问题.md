`docker rmi id`  //删除某个镜像ID，删除后，ID仍然存在，但镜像名显示为<none>  
![](https://img-blog.csdnimg.cn/20191217145005506.png)  
再次删除，`docker rm -f abd3fc84b335`  
![](https://img-blog.csdnimg.cn/2019121714544292.png)  

docker有两个删除命令：  
rm: Remove one or more containers
rmi: Remove one or more images  
由于images被某人container引用，若不将引用的container销毁，image无法删除，删除运行过的images必须首先删除container  
~~~shell
查看镜像状态
docker ps -a     //要删除的images镜像仍在被使用
~~~
![](https://img-blog.csdnimg.cn/20191217150639464.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3dlaXhpbl80NDkwNjk3Nw==,size_16,color_FFFFFF,t_70)  
~~~shell
删除前确保container处于停用状态，若处于running状态，则将container 停用
docker ps   //查看容器运行状态
docker stop container id
docker rmi/rm image id

~~~
