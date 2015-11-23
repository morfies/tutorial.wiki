`node`和`redis`都是单线程模式，`node`底层都是以事件回调的方式，在某个事件未发生时，可能有多个回调已经注册；`redis`的所有指令是依次执行，但各个客户端所发出的指令是可能被交替的，因为各个业务服务器到`redis`服务器的时间是不确定的。

**场景**：
* 类似秒杀系统的各种场景，比如我们系统中的限量众筹功能，资源有限的情况下，在高并发用户请求到来时，需要对可变资源加锁处理
* 系统中用户注册提供的是摇号机制，即整个学号池从小到大一次性生成几十万数据，学号池放在`mysql`中，`redis`中会从整个池子前段一小部分数据拿出，给用户分配学号时，再从此`redis`部分中每次取靠前的一小部分出来随机一个返回给用户，返回的学号即在`redis`中清除，防止被其它用户摇中，但是`mysql`学号池中的学号只能在学号注册成功后才清除，表示该学号被占用。那么，当`redis`中的学号被摇完之后，是需要补充新一批进入的，这个补充，是直接从`mysql`中取最小的一批入驻，因为`mysql`中的所有学号都是未被使用的，并且，这个补充的操作，有且只能有一次，如果有多次，会导致`redis`中有重复学号(`redis`中没有用`set`，使用的是`list`)，那么这里对`redis`中`studentList`的操作，我也是用加锁的方式处理的。在`studentList`中的学号数量小于1时，触发补充学号操作，在此过程中，需要一把锁`studentList.lock`(这个key随意命名)，防止多个客户端同时补充重复学号。

`redis`的分布式锁住要涉及到的命令有`setnx` `get` `getset`  
`setnx key value` 就是在key不存在时，将key的string值设为value，如果返回1，表示key设置成功；返回0，表示设置失败。  
`getset key value` 将key设置为value，并且同时返回该key所关联的old value。如果key不存在，返回null。  

对于`studentList.lock`，我们先使用`setnx`对其进行操作  
* 如果返回1，则表明我们获得了锁，该锁的`value`可以是`Date.now() + expireTime`。然后我们就可以操作该锁对应的敏感资源了
* 如果返回0，则表明该锁被别人占用，那么我们需要进行下一步判断，因为占用该锁的`client`可能已经异常退出，死锁
  * 于是我们`get studentList.lock`获得该锁的内容，这是设置该锁的`client`所设置的时间戳`oldtime1`，如果该`oldtime1 > Date.now()`，表明该锁还未过期，我们需要继续等待
  * 如果`oldtime1 < Date.now()`，表明该锁已经过期，需要下一步操作(注意，操作这一步可能同时存在多个`client`)
    * 调用getset给锁设置一个新`value`，值为`newtime`，并获取其`old value`，值为`oldtime2`
      * 如果`oldtime1 == oldtime2`，表明获得锁成功
      * 如果`oldtime2`为`null`，表明`lock`被删掉了，我们可以尝试重新创建锁
        * `setnx` 如果返回1，成功获得锁，如果返回0可以选择放弃或者继续尝试

参考资料：  
http://blog.csdn.net/ugg/article/details/41894947  
http://www.blogjava.net/caojianhua/archive/2013/01/28/394847.html  
WarLock:  
https://github.com/thedeveloper/warlock  
https://engineering.gosquared.com/distributed-locks-using-redis  
RedLock:  
http://antirez.com/news/77  
http://redis.io/topics/distlock  


