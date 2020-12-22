# Welcome to the super-wiki Docker Install redis!


##拉取镜像
docker pull redis


##生成容器
###### -p 映射端口  -v 数据卷共享目录     -d 后台运行
docker run -p 6379:6379 -v /opt/redis/data:/data  -d redis redis-server --appendonly yes --requirepass "redis"

##解释说明
-p 6379:6379 : 将容器的6379端口映射到主机的6379端口<br>
-v /opt/redis/data:/data : 将主机中当前目录下的data挂载到容器的/data<br>
redis-server --appendonly yes : 在容器执行redis-server启动命令，并打开redis持久化配置<br>

##进入容器
docker exec -it mytomcat /bin/bash


##tomcat位置
/usr/local/tomcat


##遇见的问题
  