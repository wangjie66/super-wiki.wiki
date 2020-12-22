# Welcome to the super-wiki Docker Install-pull!


###切换镜像源
vi /etc/docker/daemon.json 如果没有新建这个文件即可

·修改   "registry-mirrors": ["http://hub-mirror.c.163.com"]

·重启   systemctl restart docker.service

###国内加速的镜像地址
Docker中国区官方镜像
https://registry.docker-cn.com

网易
http://hub-mirror.c.163.com

ustc 
https://docker.mirrors.ustc.edu.cn


中国科技大学
https://docker.mirrors.ustc.edu.cn

阿里云容器  服务
https://cr.console.aliyun.com/


###应用服务器
docker pull tomcat:9.0-jdk8-corretto

###消息队列
docker pull rabbitmq      <br>
docker pull docker pull rmohr/activemq     <br>
docker pull wurstmeister/kafka:latest

###注册中心
docker pull zookeeper
docker pull springcloud/eureka
docker pull nacos/nacos-server

###代理服务器
docker pull nginx

###开发环境
docker pull php

###缓存
docker pull redis


###全文检索
docker pull kibana  <br>
docker pull elasticsearch  


 