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

### 4.1 前期准备工作

前期准备工作：准备centos7镜像。

```shell
[root@shjava101 ~]# docker search centos
[root@shjava101 ~]# docker pull centos:7
```

现在我们通过centos镜像来运行centos这个容器：

```shell
[root@shjava101 ~]# docker run -it 5d0da3dc9764 /bin/bash
[root@08f77f750842 /]# vim a.txt
bash: vim: command not found
[root@08f77f750842 /]# ifconfig
bash: ifconfig: command not found
[root@08f77f750842 /]# java -version
bash: java: command not found
```

我们发现这个centos容器里面vim ifconfig 工具以及java8的环境都没有。因为我们现在运行的centos7容器只具备最基本的环境。我们需要自己进行相关功能的加强。

### 4.2 编写dockerfile文件

第一步：新开一个命令窗口，新建一个文件夹myfile，并上传一个linux版本的jdk

```shell
[root@shjava101 ~]# cd /
[root@shjava101 /]# mkdir myfile
[root@shjava101 /]# cd myfile/
[root@shjava101 myfile]# pwd
/myfile
[root@shjava101 myfile]# ll
total 185312
-rw-r--r--. 1 root root 189756259 Jan 22 21:06 jdk-8u161-linux-x64.tar.gz
```

第二步：编写Dockerfile文件

在myfile目录下面，编写DockerFile文件，注意文件名称首字母一定要是大写的D。

```shell
[root@shjava101 ~]# vim Dockerfile
```

并在文件里面编写如下内容：

```shell
FROM centos:7
MAINTAINER krisswen<krisswen@sina.cn>
ENV MYPATH /usr/local
WORKDIR $MYPATH
#安装vim编辑器
RUN yum -y install vim
#安装ifconfig命令查看网络IP
RUN yum -y install net-tools
#安装java8及lib库
RUN yum -y install glibc.i686
RUN mkdir /usr/local/java
#ADD 是相对路径jar,把jdk-8u161-linux-x64.tar.gz添加到容器中,安装包必须要和Dockerfile文件在同一位置
ADD jdk-8u161-linux-x64.tar.gz /usr/local/java/
#配置java环境变量
ENV JAVA_HOME /usr/local/java/jdk1.8.0_161
ENV JRE_HOME $JAVA_HOME/jre
ENV CLASSPATH $JAVA_HOME/lib/dt.jar:$JAVA_HOME/lib/tools.jar:$JRE_HOME/lib:$CLASSPATH
ENV PATH $JAVA_HOME/bin:$PATH
EXPOSE 80

CMD echo $MYPATH
CMD echo "success--------------ok"
CMD /bin/bash
```

第三步：运行Dockerfile

```shell
docker build -t 镜像名称:标签名称 .
```

**注意：标签名称后面有个空格和点**

```shell
[root@shjava101 myfile]# docker build -t newcentos7:1.0 .
```

第四步：运行镜像

```shell
[root@shjava101 myfile]# docker run -it 12394db42321 /bin/bash
```

### 4.3 虚悬镜像

镜像名称和标签都为 <none> 的镜像就是虚悬镜像。当我们在重构镜像的过程中有可能产生虚悬镜像。这种镜像没有实际的价值，一般需要将其删除。

![](img/虚悬镜像.png)

我们也可以自己构建一个虚悬镜像。

```shell
[root@shjava101 myfile]# mkdir test
[root@shjava101 myfile]# cd test
[root@shjava101 test]# vim Dockerfile
```

在Dockerfile文件中输入以下内容：

```shell
FROM mysql:5.7
CMD echo 'success'
```

保存并退出，build镜像：

```shell
[root@shjava101 test]# docker build .
```

现在我们需要查看所有的虚悬镜像，然后将所有的虚悬镜像全部删除：

```shell
[root@shjava101 test]# docker image ls -f dangling=true # 查看所有的虚悬镜像
REPOSITORY TAG IMAGE ID CREATED SIZE
<none> <none> 2c4e05432405 4 minutes ago 448MB
<none> <none> e2727622a1a7 28 minutes ago 231MB
[root@shjava101 test]# docker image prune # 删除所有的虚悬镜像
WARNING! This will remove all dangling images.
Are you sure you want to continue? [y/N] y
```



## 5. 使用Dockerfile进行微服务部署

### 5.1 编写一个微服务

第一步：引入依赖

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>2.5.6</version>
</parent>
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
        <version>2.5.6</version>
    </dependency>
</dependencies>
<build>
    <plugins>
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
        </plugin>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-resources-plugin</artifactId>
            <version>3.1.0</version>
        </plugin>
    </plugins>
</build>
```

第二步：编写启动类

```java
@SpringBootApplication
public class App {
    public static void main(String[] args) {
        SpringApplication.run(App.class,args);
    }
}
```

第三步：编写配置文件application.yml

```yml
server:
	port: 7001
```

第四步：编写controller

```java
@RestController
@RequestMapping("demo1")
public class HelloController {
    @RequestMapping("hello")
    public String hello(){
        return "hello,docker....";
    }
}
```

第五步：运行package命令，打成jar包

![](img/jar.png)

第六步：将打好的jar包上传至指定目录

```shell
[root@shjava101 myfile]# mkdir springboot
[root@shjava101 myfile]# cd springboot/
[root@shjava101 springboot]# ll
total 4
-rw-r--r--. 1 root root 3089 Jan 22 22:43 docker-springboot-project-1.0-
SNAPSHOT.jar
```

### 5.2 编写Dockerfile，打成jar包

使用vim命令创建Dockerfile文件，并输入以下内容：

```shell
# 基础镜像使用java
FROM java:8
# 作者
MAINTAINER wen
# VOLUME 指定临时文件目录为/tmp，在主机/var/lib/docker目录下创建了一个临时文件并链接到容器的/tmp
VOLUME /tmp
# 将jar包添加到容器中并更名为springboot_docker.jar
ADD docker-springboot-project-1.0-SNAPSHOT.jar springboot_docker.jar
# touch命令的作用是修改这个文件的访问时间和修改时间为当前时间,不会修改文件的内容。
RUN bash -c 'touch /springboot_docker.jar'
ENTRYPOINT ["java","-jar","/springboot_docker.jar"]
#暴露7001端口作为微服务
EXPOSE 7001
```

保存并退出之后，接下来使用Dockerfile文件打成镜像：

```shell
[root@shjava101 springboot]# docker build -t springboot_docker:1.1 .
```

### 5.3 运行容器，访问并测试

首先我们查看镜像是否打包成功:

```shell
[root@shjava101 springboot]# docker images
REPOSITORY TAG IMAGE ID
CREATED SIZE
springboot_docker 1.1 9f07e1ccb71c 5
minutes ago 643MB
```

接下来我们通过镜像运行一个容器：

```shell
[root@shjava101 springboot]# docker run -d -p 7001:7001 springboot_docker:1.1
073e9b29cd18efd45fc2cc9a6846fcea062f966d3408aabd81121fc77f8c6425
[root@shjava101 springboot]# docker ps
CONTAINER ID IMAGE COMMAND CREATED
STATUS PORTS NAMES
073e9b29cd18 springboot_docker:1.1 "java -jar /springbo…" 3 seconds ago
Up 2 seconds 0.0.0.0:7001->7001/tcp, :::7001->7001/tcp eager_hodgkin
```

