# Welcome to the super-wiki Docker Install tomcat!


##拉取镜像
docker pull tomcat:9.0.41-jdk8-corretto


##生成容器
###### -p 映射端口  -v 数据卷共享目录     -d 后台运行
docker run -p 80:8080 --name mytomcat  -v /opt/dockerswap:/opt/dockerswap -d tomcat:9.0.41-jdk8-corretto


##进入容器
docker exec -it mytomcat /bin/bash


##tomcat位置
/usr/local/tomcat



##遇见的问题
  