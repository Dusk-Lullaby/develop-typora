# DockerFile

## 1. 什么是DockerFile

什么是DockerFile?Dockerfile是用来构建**Docker**镜像**的文本文件，是由一条条构建镜像所需的指令和参数构成的脚本。所以我们得知，DockerFile是用来构建Docker镜像的。

以前我们可以通过docker commit命令将一个容器重新打成一个新的镜像。但是在微服务中，我们可能需要配置很多参数，并且这些参数可能是实时动态变化的，而且微服务还需要和许多中间件之间建立联系。这个时候使用docker commit将微服务制作成镜像就不太方便了，这个时候docker file就可以解决问题。

对于dockerfile的学习，我们可以参照官网：https://docs.docker.com/engine/reference/builder/

![](img/file.png)

那我们如何通过dockerFile构建镜像?我们只需要3个步骤即可：

>   编写Dockerfile文件
>
>   docker build命令构建镜像
>
>   docker run 镜像运行容器实例



## 2. DockerFile构建过程解析

### 2.1 DockerFile基础知识

每条保留字指令都必须为大写字母且后面要跟随至少一个参数。

(https://docs.docker.com/engine/reference/builder/)：

1.   指令按照从上到下，顺序执行。
2.   \#表示注释。
3.   每条指令都会创建一个新的镜像层并对镜像进行提交。

### 2.2 Docker执行DockerFile的大致流程

1.   docker从基础镜像运行一个容器
2.   执行一条指令并对容器作出修改
3.   执行类似docker commit的操作提交一个新的镜像层
4.   docker再基于刚提交的镜像运行一个新容器
5.   执行dockerfile中的下一条指令直到所有指令都执行完成

总结：

从应用软件的角度来看，Dockerfile、Docker镜像与Docker容器分别代表软件的三个不同阶段，

Dockerfile是软件的原材料

Docker镜像是软件的交付品

Docker容器则可以认为是软件镜像的运行态，也即依照镜像运行的容器实例

Dockerfile面向开发，Docker镜像成为交付标准，Docker容器则涉及部署与运维，三者缺一不可，合力充当Docker体系的基石。

![](img/file2.png)

1.   Dockerfile，需要定义一个Dockerfile，Dockerfile定义了镜像需要的一切东西。Dockerfile涉及的内容包括执行代码或者是文件、环境变量、依赖包、运行时环境、动态链接库、操作系统的发行版、服务进程和内核进程(当应用进程需要和系统服务和内核进程打交道，这时需要考虑如何设计namespace的权限控制)等等;

2.   Docker镜像，在用Dockerfile定义一个文件之后，docker build时会产生一个Docker镜像，当运行 Docker镜像时会真正开始提供服务;

3.   Docker容器，容器是直接提供服务的。



## 3. DockerFile常用保留字指令

参考tomcat8的dockerfile入门：https://github.com/docker-library/tomcat/blob/master/8.5/jdk8/corretto-al2/Dockerfile

### 3.1 FROM

基础镜像，当前新镜像是基于哪个镜像的，指定一个已经存在的镜像作为模板，第一条必须是from。比如我们上图的tomcat镜像，第一句就是from amazoncorretto:8-a12-jdk.这句话的意思就是这个tomcat镜像是基于amazoncorretto:8-a12-jdk这个镜像制作的。

### 3.2 MAINTAINER

描述镜像维护者的姓名和邮箱地址。

### 3.3 RUN

容器构建的时候需要运行的命令。也就是dockerfile在构建的时候(build)需要执行的命令。运行命令的格式有两种。一种是shell格式，一种是exec格式。

*   shell

    RUN 命令行命令 等同于在终端操作的shell命令。

    比如 RUN yum -y install vim. 就相当于在构建镜像的时候安装vim工具。

*   exec

    具体语法格式如下：

    ![](img/exec.png)

**总结：RUN是在docker build 的时候运行的**

### 3.4 EXPOST

当前容器对外暴露的端口。

### 3.5 WORKDIR

指定在创建容器后，终端默认登陆的进来工作目录，一个落脚点。我们以tomcat镜像为例，让我们启动运行一个tomcat容器之后，我们观察进入容器之后的默认目录：

```shell
[root@shjava101 ~]# docker run -it -p 8080:8080 tomcat /bin/bash
root@99d0a0da1a9f:/usr/local/tomcat# pwd
/usr/local/tomcat
```

我们发现现在进入tomcat容器之后的默认目录就是/usr/local/tomcat

### 3.6 USER

指定该镜像以什么样的用户去执行，如果都不指定，默认是root。一般我们都是以root用户去运行我们的镜像。

### 3.7 ENV

用来在构建镜像过程中设置环境变量。这个环境变量可以在后续的任何RUN指令中使用，这就如同在命令前面指定了环境变量前缀一样；

也可以在其它指令中直接使用这些环境变量。我们以tomcat的环境变量为例：

ENV CATALINA_HOME /usr/local/tomcat。

WORKDIR $CATALINA_HOME。

这就证明了为什么tomcat容器运行之后的默认落脚点是/usr/local/tomcat。

### 3.8 VOLUME

容器数据卷，用于数据保存和持久化工作。

### 3.9 ADD

将宿主机目录下的文件拷贝进镜像且会自动处理URL和解压tar压缩包。

### 3.10 COPY

类似ADD，拷贝文件和目录到镜像中。 将从构建上下文目录中 <源路径> 的文件/目录复制到新的一层的镜像内的 <目标路径> 位置。

语法格式：

```she
COPY src dest 或者
COPY ["src","dest"]
src:源文件或者源目录
dest:容器内的指定路径，该路径不用事先建好，路径不存在的话，会自动创建。
```

### 3.11 CMD

指定容器启动后的要干的事情。CMD后面跟的指令格式和RUN类似，也有两种格式：

![](img/cmd.png)

我们以tomcat容器为例，我们首先启动tomcat容器：

```shell
[root@shjava101 ~]# docker run -it -p 8080:8080 30ef4019761d
```

发现如下效果：

![](img/cmd2.png)

我们发现启动tomcat容器的时候，显示了很多启动日志信息。为什么这样呢，就是因为tomcat的dockerfile里面的最后一句话：

CMD ["catalina.sh","run"]。也就是运行了catalina.sh命令。

**需要注意的是： Dockerfile 中可以有多个 CMD 指令，但只有最后一个生效，CMD 会被 docker run之后的参数替换。**

这句话是什么意思呢？

我们以如下这条命令为例启动tomcat，我们在最后面加上了一句/bin/bash命令：

```shell
[root@shjava101 ~]# docker run -it -p 8080:8080 30ef4019761d /bin/bash
```

此时我们发现，tomcat容器启动之后，相关的启动日志信息没有出现：

![](img/cmd3.png)

这就说明了catalina.sh命令没有运行，为什么 因为相当于使用CMD运行了/bin/bash命令，覆盖了catalina.sh命令。如下所示：

```shell
CMD ["catalina.sh","run"]
CMD ["/bin/bash","run"]
```

最后一定要注意区分RUN和CMD命令的区别：

**RUN命令是docker build(构建)的时候运行。CMD是docker run的时候运行。**

### 3.12 ENTRYPOINT

也是用来指定一个容器启动时要运行的命令，它类似于 CMD 指令，但是ENTRYPOINT不会被docker run后面的命令覆盖， 而且这些命令行参数会被当作参数送给 ENTRYPOINT 指令指定的程序。

命令格式：

![](img/entryponit1.png)

ENTRYPOINT可以和CMD一起用，一般是变参才会使用 CMD ，这里的 CMD 等于是在给 ENTRYPOINT传参。当指定了ENTRYPOINT后，CMD的含义就发生了变化，不再是直接运行其命令而是将CMD的内容作为参数传递给ENTRYPOINT指令。

案例如下：假设已通过 Dockerfile 构建了 nginx:test 镜像：

![](img/entrypoint2.png)

| 是否传参         | 按照dockerFile编写执行         | 传参运行                                     |
| ---------------- | ------------------------------ | -------------------------------------------- |
| Docker命令       | docker run nginx:test          | docker run nginx:test -c /etc/nginx/new.conf |
| 衍生出的实际命令 | nginx -c /etc/nginx/nginx.conf | nginx -c /etc/nginx/new.conf                 |



## 4. DockerFile案例

需求：自定义镜像centos。要求Centos7镜像具备vim+ifconfig+jdk8