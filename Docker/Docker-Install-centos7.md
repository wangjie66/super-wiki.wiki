# Welcome to the super-wiki Docker Install centos7!


##1、准备

####切换阿里镜像【非必须】
· curl -o /etc/yum.repos.d/CentOS-Base.repo http://mirrors.aliyun.com/repo/Centos-7.repo

· CentOS7能上外网

· yum -y install gcc

· yum -y install gcc-c++

##2、安装

####· 安装依赖包

yum install -y yum-utils device-mapper-persistent-data lvm2

####· 设置stable镜像仓库

yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo

或

yum-config-manager --add-repo http://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo

####· 更新yum软件包索引

yum makecache fast

####· 安装docker

#####· 安装指定版本

yum list docker-ce.x86_64  --showduplicates | sort -r    #从高到低列出Docker-ce的版本

该软件包名称是软件包名称（docker-ce）加上版本字符串（第二列），从第一个冒号（:）一直到第一个连字符，并用连字符（-）分隔。

例如：指定版本（docker-ce-18.09.9）进行安装：

yum install docker-ce-<VERSION_STRING> docker-ce-cli-<VERSION_STRING> containerd.io

例如：
yum install docker-ce-18.09.9 docker-ce-cli-18.09.9 containerd.io

#####· 安装最新版本

yum -y install docker-ce

####· 启动docker

systemctl start docker

####· 测试docker

docker version 




