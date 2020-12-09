# Welcome to the super-wiki CentOS firewall!

`#!/bin/bash
PATH=/sbin:/bin:/usr/sbin:/usr/bin; export PATH

####清除预设表filter中的所有规则链的规则
iptables -F
####清除预设表filter中使用者自定链中的规则
iptables -X

###设定预设规则
####禁止其他未允许的规则访问
iptables -P INPUT DROP
####允许所有本机向外的访问
iptables -P OUTPUT ACCEPT
####禁止其他未允许的规则访问
iptables -P FORWARD DROP

####允许ping
iptables -A INPUT -p icmp -j ACCEPT
####允许loopback
iptables -A INPUT -i lo -j ACCEPT
####允许所有已经建立的和相关的连接通行
iptables -A INPUT -m state --state RELATED,ESTABLISHED -j ACCEPT

####开启ssh,80端口
iptables -A INPUT -p tcp -m tcp --dport 2234 -j ACCEPT
//#iptables -A INPUT -p tcp -m tcp --dport 80 -j ACCEPT
//#iptables -A INPUT -p tcp -m tcp --dport 8080 -j ACCEPT
####FTP服务器,开启21端口
//#iptables -A INPUT -p tcp --dport 21 -j ACCEPT
//#iptables -A INPUT -p tcp --dport 10000:20000 -j ACCEPT
//#iptables -A INPUT -p tcp --dport 2121 -j ACCEPT
//#iptables -A INPUT -p tcp --dport 30000:40000 -j ACCEPT

####允许指定ip的所有请求
//#iptables -A INPUT -p all -s 10.0.1.30 -j ACCEPT


####减少不安全的端口连接
iptables -A OUTPUT -p tcp --sport 31337 -j DROP
iptables -A OUTPUT -p tcp --dport 31337 -j DROP

####屏蔽指定ip
//#iptables -A INPUT -p tcp -s 192.168.10.1 -j DROP
//#允许某个IP段远程访问ssh
//#iptables -A INPUT -p tcp -m tcp --dport 22 -s 192.168.64.0/24 -j ACCEPT
####允许某个IP的所有请求
//#iptables -A INPUT -p all -s 192.168.10.1/30 -j ACCEPT

####允许指定网段通过、指定网口通过SSH连接本机
//#iptables -A INPUT -i eth0 -p tcp -s 192.168.10.0/24 --dport 22 -m state --state NEW,ESTABLESHED -j ACCEPT
//#iptables -A OUTPUT -o eth0 -p tcp --sport 22 -m state --state ESTABLISHED -j ACCEPT
//#iptables -A INPUT -i eth0 -p tcp -s 192.168.10.0/24 --dport 22 -m state --state ESTABLESHED -j ACCEPT
//#iptables -A OUTPUT -o eth0 -p tcp --sport 22 -m state --state NEW,ESTABLISHED -j ACCEPT

####开启转发功能
//#iptables -A FORWARD -i eth0 -o eth1 -m state --state RELATED,ESTABLISHED -j ACCEPT
//#iptables -A FORWARD -i eth1 -o eh0 -j ACCEPT

####丢弃坏的TCP包
//#iptables -A FORWARD -p TCP ! --syn -m state --state NEW -j DROP

####处理IP碎片数量,防止攻击,允许每秒100个
//#iptables -A FORWARD -f -m limit --limit 100/s --limit-burst 100 -j ACCEPT

####设置ICMP包过滤,允许每秒1个包,限制触发条件是10个包
//#iptables -A FORWARD -p icmp -m limit --limit 1/s --limit-burst 10 -j ACCEPT

####丢弃非法连接
//#iptables -A INPUT -m state --state INVALID -j DROP
//#iptables -A OUTPUT -m state --state INVALID -j DROP
//#iptables -A FORWARD -m state --state INVALID -j DROP

/etc/init.d/iptables save
/etc/init.d/iptables restart