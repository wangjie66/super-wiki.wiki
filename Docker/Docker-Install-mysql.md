# Welcome to the super-wiki Docker Install mysql!


##拉取镜像
docker pull mysql


##生成容器
###### -p 映射端口  -v 数据卷共享目录  设置mysql.root的密码  -d 后台运行
docker run -p 3306:3306 --name mysql1 --restart=always -v /opt/mysql/conf:/etc/mysql/conf.d -v /opt/mysql/logs:/logs -v /opt/mysql/data:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=root -d mysql


##进入容器
docker exec -it mysql1 /bin/bash


##进入mysql
mysql -uroot -proot


##遇见的问题
###Mysql 8连接报错 2059 - Authentication plugin 'caching_sha2_password' cannot be loaded:

//修改加密规则<br>
ALTER USER 'root'@'%' IDENTIFIED BY 'root' PASSWORD EXPIRE NEVER; 

//修改密码<br>
ALTER USER 'root'@'%' IDENTIFIED WITH mysql_native_password BY 'root';  

//刷新<br>
FLUSH PRIVILEGES