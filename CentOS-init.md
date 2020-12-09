# Welcome to the super-wiki CentOS init!

使用定制的标准化的centos7.4自动安装后，需初始化一些设置。

###1 设置主机名
hostnamectl set-hostname XXXX或vim /etc/hostname
设置主机ip 及dns
vim /etc/sysconfig/network-scripts/ifcfg-网络接口名称
service network restart

###2 dns修改
修改resolv.conf,新增dns配置
//master DNS
nameserver 114.114.114.114
//slaver DNS
nameserver 8.8.4.4

###3 设置时间同步

修改ssh端口
推荐把sshd默认端口号22改为比1024大的端口号。大多数的端口扫描器默认只扫描1024以下的端口
vi /etc/ssh/sshd_config
//Port 22
Port 2234

###4 设置系统防火墙规则
安装 iptables-services 并且禁用 firewalld ，启用 iptables
systemctl stop firewalld.service #停止firewall
systemctl disable firewalld.service #禁止firewall开机启动
firewall-cmd --state #查看默认防火墙状态（关闭后显示notrunning，开启后显示running）
yum install iptables-services
service iptables restart
systemctl enable iptables.service
执行iptables.sh 导入防火墙规则
具体的可以查看[这里](CentOS-firewall.md)




###5 优化系统内核配置
vi /etc/security/limits.conf #在最后一行添加以下代码
soft nproc unlimited
hard nproc unlimited
soft nofile 655350
hard nofile 655350
