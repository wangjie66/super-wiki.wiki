# Welcome to the super-wiki Docker Install mysql!


##拉取镜像
1、docker pull mysql


##生成容器
###### -p 映射端口  -v 数据卷共享目录  设置mysql.root的密码  -d 后台运行
2、docker run -p 3306:3306 --name mysql1 -v /opt/mysql/conf:/etc/mysql/conf.d -v /opt/mysql/logs:/logs -v /opt/mysql/data:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=root -d mysql


##进入容器
3、docker exec -it mysql1 /bin/bash


##进入mysql
mysql -uroot -proot