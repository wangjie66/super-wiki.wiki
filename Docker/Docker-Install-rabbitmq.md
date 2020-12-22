# Welcome to the super-wiki Docker Install rabbitmq!


##拉取镜像
docker pull rabbitmq 


##生成容器
###### -p 映射端口  -v 数据卷共享目录     -d 后台运行
docker run -d -p 15672:15672  -p  5672:5672  -e RABBITMQ_DEFAULT_USER=admin -e RABBITMQ_DEFAULT_PASS=admin --name myrabbitmq --hostname=rabbitmqhostone  rabbitmq:latest


##参数解释
15672 ：表示 RabbitMQ 控制台端口号，可以在浏览器中通过控制台来执行 RabbitMQ 的相关操作。<br>
5672 : 表示 RabbitMQ 所监听的 TCP 端口号，应用程序可通过该端口与 RabbitMQ 建立 TCP 连接，完成后续的异步消息通信<br>
RABBITMQ_DEFAULT_USER：用于设置登陆控制台的用户名，这里我设置 admin<br>
RABBITMQ_DEFAULT_PASS：用于设置登陆控制台的密码，这里我设置 admin<br>
容器启动成功后，可以在浏览器输入地址：http://ip:15672/ 访问控制台<br>
我的服务器是阿里云服务器，所以还需要去开放一下端口，否则是无法访问的。<br>
这里有一个很重要的问题：RabbitMQ出于安全的考虑，默认是只能访问localhost:15762访问的，如果想用其他ip，是需要自己配置的。<br>



##启动插件
进入容器执行<br>
rabbitmq-plugins enable rabbitmq_management



##默认用户名和密码
guest/guest


##访问地址
http://IP:15672/




##遇见的问题
  