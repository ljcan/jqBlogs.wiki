## kafka简介以及原理
Apache kafka 是分布式的发布以及订阅的消息系统，由LinkedIn公司开发，之后成为Apache的顶级项目，kafka是一种可扩展，高效，可扩展，稳定，分布式的，可分区以及复制的提交日志的服务。

**Apache Kafka与传统的消息队列系统相比，有以下不同：**

* 它是分布式的系统，易于扩展
* 同时支持多个生产者和消费者使用提高消息吞吐量。
* 支持多订阅者，失败时能够自动平衡消费者。
* 它将消息持久化到磁盘，可批量消费，如ETL，以及实时应用程序。

**其架构图如下：**

![kafka01](https://github.com/ljcan/jqBlogs/blob/master/QQ%E6%88%AA%E5%9B%BE20180513151634.png)

![kafka02](https://github.com/ljcan/jqBlogs/blob/master/kafka02.png)

它依赖于zookeeper，因此需要安装zookeeper，但是它内部自带zookeeper，不过一般使用外部的（和hbase一样）：

**1. 启动zookeeper**

**2. 启动kafka：**

   2.1 ：启动Kafka集群（后台启动）：

	nohup bin/kafka-server-start.sh config/server.properties &
 
   2.2 ：创建topic命令：

	bin/kafka-topics.sh --create --zookeeper hadoop-senior.shinelon.com:2181 --replication-factor 1 --partitions 1 -- 
        topic test

   2.3 ：查看已用topic：

	bin/kafka-topics.sh --list --zookeeper hadoop-senior.shinelon.com:2181

   2.4 ：生产数据：

	bin/kafka-console-producer.sh --broker-list hadoop-senior.shinelon.com:9092 --topic test

   2.5 ：消费数据：

	bin/kafka-console-consumer.sh --zookeeper hadoop-senior.shinelon.com:2181 --topic test --from-beginning