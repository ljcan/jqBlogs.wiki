### 1.Spark Streaming IDEA启动报错（报错原因未知）
```
java.io.IOException: Could not locate executable null\bin\winutils.exe in the Hadoop binaries.
    at org.apache.hadoop.util.Shell.getQualifiedBinPath(Shell.java:318)
    at org.apache.hadoop.util.Shell.getWinUtilsPath(Shell.java:333)
    at org.apache.hadoop.util.Shell.<clinit>(Shell.java:326)
    at org.apache.hadoop.util.StringUtils.<clinit>(StringUtils.java:76)
    at org.apache.hadoop.security.Groups.parseStaticMapping(Groups.java:93)
```
在代码前面加入下面的代码：

```
    val path = new File(".").getCanonicalPath()
    //File workaround = new File(".");
    System.getProperties.put("hadoop.home.dir", path)
    new File("./bin").mkdirs()
    new File("./bin/winutils.exe").createNewFile()
```

或者也可以下载win.exe放入hadoop/bin目录下。

### 2.Spark Streaming集成Kafka报错：

报错日志显示不能连接到Zkclient，观察控制台日志发现刚开始连接到服务器，然后又断开了，然后又将服务器地址映射到了localhost，找不到信息然后报错，刚开始很纳闷这是为什么，从检查到hosts映射文件到检查配置文件感觉都没错，（碰巧搭建了VPS服务器，以为是代理服务器的问题，查看了半天发现并不是，然后百度，大概锁定了原因），查看了[kafka报错](https://blog.csdn.net/qq_22027637/article/details/78529351)这篇博客才发现Spark Streaming集成Kafka如果在控制台开发必须还要设置advertised.host.name属性，否则它会映射到远程主机上为localhost，肯定会报错，大概日志信息如下：
```
Connected to hadoop-senior04.shinelon.com for producing
Disconnecting from hadoop-senior04.shinelon.com:9092
Connected to localhost:9092 for producing
Disconnecting from localhost:9092

```
