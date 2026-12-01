# redis发布和订阅

## 1. 什么是redis的发布和订阅

Redis 发布订阅 (pub/sub) 是一种消息通信模式：发送者 (pub) 发送消息，订阅者 (sub) 接收消息。Redis 客户端可以订阅任意数量的频道。

完成redis的发布和订阅需要两个步骤：

1.   客户端(订阅者)需要订阅频道。

     ![](img/发布和订阅1.png)

2.   当发送者(生产者)给这个频道发布消息后，消息就会发送给订阅的客户端。

     ![](img/发布和订阅2.png)



## 2. 发布订阅的实现

*   打开一个客户端1订阅channel1

    ```shell
    [root@xq100 bin]# redis-cli
    127.0.0.1:6379> subscribe channel1
    Reading messages... (press Ctrl-C to quit)
    1) "subscribe"
    2) "channel1"
    3) (integer) 1
    ```

*   打开客户端2，发送消息hello

    ```shell
    [root@xq100 bin]# redis-cli
    127.0.0.1:6379> publish channel1 hello
    (integer) 1
    ```

    