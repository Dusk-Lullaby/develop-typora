# shell编程

## 1. 第一个shell程序

什么是shell：

Shell 是一个命令行解释器，它为用户提供了一个向 Linux 内核发送请求以便运行程序的界面系统级程序，用户可以用 Shell 来启动、挂起、停止甚至是编写一些程序。下面我们用一幅图来解释什么是shell。

![](img/shell.png)

为什么学习shell：

*   Linux 运维工程师在进行服务器集群管理时，需要编写 Shell 程序来进行服务器管理。
*   对于 JavaEE 和 Python 程序员来说，工作的需要，会要求你编写一些 Shell 脚本进行程序或者是服务器的维护，比如编写一个定时备份数据库的脚本。
*   对于大数据程序员来说，需要编写 Shell 程序来管理集群。

shell脚本的编写执行方式

*   脚本格式要求
    *   脚本以#!/bin/bash 开头
    *   脚本需要有可执行权限
*   脚本的常用执行方式
    *   给要执行的脚本文件，添加可执行权限
    *   直接用 sh 脚本文件名 命令执行，不用赋予脚本可执行权限

## 2. shell的变量

Linux 中 Shell 的变量分为系统变量和用户自定义变量。系统变量：$HOME、$PWD、$SHELL、$USER等等。比如：echo $HOME 等等。我们可以使用set命令显示当前 Shell 中所有变量。

查询指定的系统变量：

```shell
[root@lullaby101 shellCode]# echo $PATH
/usr/local/java/jdk1.8.0_401/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/root/bin
[root@lullaby101 shellCode]# echo $JAVA_HOME
/usr/local/java/jdk1.8.0_401
[root@lullaby101 shellCode]# echo $PWD
/root/shellCode
[root@lullaby101 shellCode]# echo $SHELL
/bin/bash
```

查询所有的系统变量：

```shell
[root@lullaby101 shellCode]# set | more
```

### 2.1 用户定义变量

我们在开发中，绝大多数使用的是用户自定义的变量。那么自定义变量该如何定义呢?

*   定义变量：变量=值（注意登号两侧没有空格）

*   撤销变量：unset 变量
*   声明静态变量：readonly 变量。注意：该变量不能用unset



```shell
#!/bin/bash
# 定义变量A
A=100
# echo $A
echo A=$A
echo "A=$A"
# 销毁变量
unset A
echo "A=$A"
# 设置静态变量
readonly B=2
echo "B=$B"
# 销毁静态变量B
unset B
echo "B=$B"

# 也可以把linux的指令的结果赋予给变量
C=`date`
echo "C=$C"
# 还有一种声明的方式
D=$(date)
echo D=$D
```

```shell
A=100
A=100
A=
B=2
./vr.sh: 第 14 行:unset: B: 无法反设定: 只读 variable
B=2
C=2026年 11月 29日 星期日 14:49:34 CST
D=2026年 11月 29日 星期日 14:49:34 CST
```

### 2.2 设置环境变量

*   基本语法

    *   export 变量名=变量值：将shell变量输出为环境变量/全局变量。

        ![](img/环境变量.png)

*   source 配置文件：让修改后的配置文件立即生效
*   echo $变量名：查询环境变量的值

案例：定义JAVA_HOME的环境变量，并在var.sh里面使用这个环境变量

![](img/环境变量1.png)

```shell
[root@xq100 java]# source /etc/profile # 让编辑之后的profile文件生效
[root@xq100 shellCode]# echo $JAVA_HOME # 输出环境变量
/usr/local/java/jdk1.8.0_161
```

我们在vr.sh脚本里面测试一下：

![](img/环境变量2.png)

```shell
[root@xq100 shellCode]# ./vr.sh
java_home=/usr/local/java/jdk1.8.0_161
```

### 2.3 设置位置参数变量

当我们执行一个 Shell 脚本时，如果希望获取到命令行的参数信息，就可以使用到位置参数变量，比如./myshell.sh 100 200 , 这个就是一个执行 shell 的命令行，可以在 myshell 脚本中获取到参数信息。

![](img/位置参数变量.png)

### 2.4 预定义变量

Shell 设计者事先已经定义好的变量，可以直接在 Shell 脚本中使用。

*   基本语法

    *   $$：当前进程的进程号

    *   $!：后台运行的最后一个进程的进程号。

    *   $?：最后一次执行的命令的返回状态。如果这个变量的值为 0，证明上一个命令正确执行；如果这个变量的值为非 0（具体是哪个数，由命令自己来决定），则证明上一个命令执行不正确。

        ```shell
        #!/bin/bash
        echo "当前进行：PID：$$"
        # 以后台的形式运行vr.sh
        ./vr.sh &
        echo "最后一个执行程序的进程PID：$!"
        echo "最后一个执行程序的状态是：$?"
        ```

        ```shell
        [root@lullaby101 ~]# chmod u+x preVar.sh 
        [root@lullaby101 ~]# ./preVar.sh 
        当前进行：PID：5544
        最后一个执行程序的进程PID：5545
        最后一个执行程序的状态是：0
        [root@lullaby101 ~]# A=100
        A=100
        A=
        B=2
        ./vr.sh: 第 13 行:unset: B: 无法反设定: 只读 variable
        B=2
        C=2026年 11月 29日 星期日 16:11:15 CST
        D=2026年 11月 29日 星期日 16:11:15 CST
        JAVA_HOME=/usr/local/java/jdk1.8.0_401
        vim preVar.sh 
        
        ```

        

## 3. shell中的运算符

运算符的功能：在脚本中实现各种运算操作

基本语法：

第一种写法：$((表达式))

第二种写法：$[表达式]

```shell
#!/bin/bash
# 输出表达式3 * （5 + 1）的值
TOTAL=$((3*(5+1)))
echo "表达式的值是:$TOTAL"

# 表达式的第二种写法
RESULT=$[3*(6+1)]
echo "表达式的值是:$RESULT"

# 表达式的第三种写法
TEMP=`expr 10 + 10`
echo "表达式的值是：$TEMP"
TEMP2=`expr 10 \* 10`
echo "temp的值是：$TEMP2"

NUM=$[$1+$2]
echo "命令行的两个参数和是:$NUM"
```

```shell
[root@lullaby101 ~]# ./oper.sh 100 200
表达式的值是:18
表达式的值是:21
表达式的值是：20
temp的值是：100
命令行的两个参数和是:300
```



## 4. shell中的条件判断

### 4.1 if判断

基本语法：[ condition ] 注意：condition前后要有空格。

```shell
if [ condition ] then
	满足if语句执行的代码
fi
```

常用的判断条件：

(1) 字符串比较 =

(2)两个整数比较 -lt(小于) -gt(大于) -le(小于等于) -ge(大于等于) -nt(不等于)

(3)按照文件权限进行判断

 -r 有读的权限

 -w 有写的权限

 -x 有可执行的权限

(4)按照文件的类型进行判断

 -f 文件存在，并且是一个常规文件

 -e 文件存在

 -d 文件存在并且文件是一个目录

应用案例：

案例1：“hello”是否等于“hello”

案例2：23是否大于等于22

案例3：/root/shellCode/a.txt是否存在

```shell
#!/bin/bash
# 案例一：“hello”是否等于“hello”
if [ "hello" = "hello" ]
then
        echo "两个字符串的值相等"
fi

# 案例2：23是否大于等于22
if [ 23 -ge 22 ]
then
        echo "大于"
fi

# 案例3：/root/shellCode/a.txt是否存在
if [ -f /root/shellCode/a.txt ]
then
        echo "这个文件存在"
fi
```

```shell
[root@lullaby101 shellCode]# ./ifdemo.sh 
两个字符串的值相等
大于
这个文件存在
条件恒成立
[root@lullaby101 shellCode]# vim ifdemo.sh 
[root@lullaby101 shellCode]# ./ifdemo.sh 
两个字符串的值相等
大于
这个文件存在
```

注意几个特殊的写法：

```shell
if [ abc ] 表示条件为true
if [ ] 表示条件为false
```

```shell
# 案例4：几个特殊情况
if [ true ]
then
        echo "条件恒成立"
fi

if [ ]
then
        echo "条件为true"
fi
```

```shell
条件恒成立
```

### 4.2 if - else 判断

基本语法：

```shell
if [ 条件判断式 ]
then
代码
elif [ 条件判断式 ]
then
代码
......
else
fi
```

应用案例：输入分数(数字)，判断是否及格。

```shell
#!/bin/bash

# if -else 语句
:<< !
if [ $1 -ge 60 ]
then
        echo "合格"
else
        echo "不合格"
fi
!

# 多重if 语句
if [ $1 -ge 80 ]
then
        echo "优秀"
elif [ $1 -ge 70 ]
then
        echo "良好"
elif [ $1 -ge 60 ]
then
        echo "及格"
else
        echo "不及格"
fi
```

```shell
[root@lullaby101 shellCode]# ./ifCase.sh 90
优秀
[root@lullaby101 shellCode]# ./ifCase.sh 80
优秀
[root@lullaby101 shellCode]# ./ifCase.sh 70
良好
[root@lullaby101 shellCode]# ./ifCase.sh 65
及格
[root@lullaby101 shellCode]# ./ifCase.sh 40
不及格
```

### 4.3 case语句

基本语法:

```shell
case $变量名 in
	"值1")
	如果变量名等于值1，执行的代码;;
	"值2")
	如果变量名等于值2，执行的代码;;
	... ...
	*)
	如果都不满足以上的条件，则执行此代码;;
esac
```

基本案例：

```shell
#!/bin/bash
case $1 in
        "1")
        echo "星期一";;
        "2")
        echo "星期二";;
        *)
        echo "其他";;
esac
```

```shell
[root@lullaby101 shellCode]# ./caseDemo.sh 2
星期二
[root@lullaby101 shellCode]# ./caseDemo.sh 1
星期一
[root@lullaby101 shellCode]# ./caseDemo.sh 4
其他
```



## 5. shell中的循环

### 5.1 for循环

基本语法1：

```shell
for 变量 in 值1 值2 值3…
do
	满足循环条件需要执行的代码
done
```

案例：循环打印命令行输入的参数

```shell
#!/bin/bash
for i in "$@"
do
        echo "数字是:$i"
done
```

```shell
[root@lullaby101 shellCode]# ./forDemo1.sh 10 20 30 40 50 60
数字是:10
数字是:20
数字是:30
数字是:40
数字是:50
数字是:60
```

基本语法2：

```shell
for((初始值;循环控制条件;变量变化))
do
	满足循环条件需要执行的代码
done
```

案例1：输出1-100的数组

案例2：求1-100之间的和

```shell
#!/bin/bash
# 案例一
for (( i=1;i<=100;i++ ))
do
        echo "输出的值是:$i"
done

#案例二
SUM=0
for (( i=1;i<=100;i++ ))
do
        SUM=$[ $SUM+$i ]
done
echo "1-100之间的和是:$SUM"
```

### 5.2 while循环

基本语法：

```shell
while [ 条件判断式 ]
do
	代码
done
```

案例：输出1-100的和

```shell
#!/bin/bash
SUM=0
i=0
while [ $i -le $1 ]
do
        SUM=$[$SUM+$i]
        i=$[$i+1]
done
echo "$SUM"
```



## 6. read读取控制台输入

基本语法：read 选项 参数

| 选项 | 功能                                                         |
| ---- | ------------------------------------------------------------ |
| -p   | 指定读取值时的提示符                                         |
| it   | 指定读取值时等待的时间（秒），如果没有在指定的时间内输入，就不再等待了(放弃输入） |

```shell
#!/bin/bash
# 读取控制台输入的值
read -t 10 -p "请输入一个数字：" NUM1
echo "用户输入的值是:$NUM1"
```

```shell
[root@lullaby101 shellCode]# ./readDemo.sh 10
请输入一个数字：10
用户输入的值是:10
[root@lullaby101 shellCode]# ./readDemo.sh
请输入一个数字：用户输入的值是:
```



## 7. shell 函数

### 7.1 系统函数

shell编程和其他编程一样，有系统函数，也可以自定义函数。系统函数我们主要介绍两个。

*   basename 获取文件名

去掉文件完整路径的多级路径 (和后缀名），返回文件名 。

基本语法：basename 文件的完整路径 [文件后缀]

应用实例：请返回/home/shellCode/a.txt的文件名(a.txt)

*   dirname 返回完整路径最前面部分

```shell
[root@lullaby101 shellCode]# pwd
/root/shellCode
[root@lullaby101 shellCode]# basename /root/shellCode/a.txt 
a.txt
[root@lullaby101 shellCode]# dirname /root/shellCode/a.txt 
/root/shellCode
```

### 7.2 自定义函数

需求：计算两个输入参数的和

```shell
#!/bin/bash
# 接收用户输入的两个数字之和
function getSum() {
        SUM=$[ $n1+$n2 ]
        echo "两个数字之和是：$SUM"
}
read -p "请输入1个数字" n1
read -p "请再输入一个数字" n2
# 调用函数
getSum $n1 $n2
```

```shell
请输入1个数字10
请再输入一个数字20
两个数字之和是：30
```



## 8. shell编程综合案例

需求：

*   每天凌晨2:30备份数据库day01到/data/backup/db;
*   备份开始和备份结束的时候，要给出相应的提示信息；
*   备份后的文件要以备份时间为文件名，并打包成tar.gz的格式，比如：2021-09-15_230201.tar.gz;
*   在备份的同时，要检查是否有10天前备份的数据库文件，如果有就将其删除。

思路分析

![](img/思路分析.png)

具体步骤见pdf

