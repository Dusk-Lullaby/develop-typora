# Docker网络

我们在Docker里面运行了tomcat和mysql两个容器，在tomcat容器里面部署了一个web项目，当我们web项目启动之后需要调用mysql里面的数据，此时需要什么网络去连接tomcat和mysql容器？这就是docker网络需要研究的内容。

## 1. Docker网络基本概述

当我们启动docker的时候，我们使用ifconfig命令查看centos7网络情况：

```shell
[root@shjava101 ~]# systemctl start docker
```

| 网络模式  | 简介                                                         |
| --------- | ------------------------------------------------------------ |
| bridge    | 为每一个容器分配、设置ip，并将容器连接到一个名为docker0的虚拟网桥，默认为该模式 |
| host      | 容器将不会虚拟出自己的虚拟网卡，设置自己的ip等。而是使用宿主机的ip的端口。 使用--network host 参数可以指定 |
| none      | 容器有独立的network namespace，但并没有对其进行任何网络设置，入分配vethpair 和网络桥接 ip等。 使用--network none参数指定。一般很少使用。 |
| container | 新创建的容器不会创建自己的网卡和设置自己的ip。而是和一个指定的容器共享ip端口范围等。 |



## 2. Docker网络基本命令

```shell
[root@shjava101 ~]# docker network help
Usage: docker network COMMAND
Manage networks
Commands:
connect Connect a container to a network
create Create a network
disconnect Disconnect a container from a network
inspect Display detailed information on one or more networks
ls List networks
prune Remove all unused networks
rm Remove one or more networks
Run 'docker network COMMAND --help' for more information on a command.
```

```shell
[root@shjava101 ~]# docker network ls # 查看网络
NETWORK ID NAME DRIVER SCOPE
402a5ca8f6ac bridge bridge local
b34e9a79539a host host local
0d6fe04a197b none null local
[root@shjava101 ~]# docker network inspect bridge # 查看指定网络的详细信息
```

```shell
[root@shjava101 ~]# docker network create network_abc # 创建一个网络
c9e6626f584e215a77e9d317de11c8e673153985ce5410002cd12710b1ebcced
[root@shjava101 ~]# docker network ls
NETWORK ID NAME DRIVER SCOPE
402a5ca8f6ac bridge bridge local
b34e9a79539a host host local
c9e6626f584e network_abc bridge local
0d6fe04a197b none null local
[root@shjava101 ~]# docker network rm network_abc # 删除指定的网络
network_abc
[root@shjava101 ~]# docker network ls
NETWORK ID NAME DRIVER SCOPE
402a5ca8f6ac bridge bridge local
b34e9a79539a host host local
0d6fe04a197b none null local
```



## 3. 容器内部网络ip的产生规则

在默认的网络情况下(bridge),容器内部的ip地址是可能会发生变化的，这种情况十分危险，比如我们想通过172.17.0.3这个ip去访问u2.但是现在却访问到了u3。



## 4. docker网络模式的详细介绍

见pdf
