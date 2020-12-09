# Welcome to the super-wiki CentOS Naming Conventions !

 总体原则：目录清晰，易于扩展，易于维护，适用于以后大规模服务器集群。
 
 服务器目录规范:
 尽量使用源码编译安装，这样应用安装目录固定，方便维护。
 应用安装目录 /opt/superj/
 脚本放置目录 /opt/script/
 软件包放置目录 /software/
 数据放置目录 /data/
 日志放置目录 /data/log
 服务器上正在运行的应用都要写入到/etc/rc.local里，并按需求设置成开机自启动。
 
 
 服务器命名规范:
 位置(XXX)_项目(XXXX)_应用(XXX)XXX
 命名：HF1_PROJECT_WEB001 ,第二台HF1_PROJECT_WEB002