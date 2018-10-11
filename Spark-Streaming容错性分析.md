**问题1：**
假设在t2，Worker挂掉了，挂掉的Worker直到t3才完全恢复，由于挂掉的原因，上一次生成的job不一定被 完全处理，因此需要重新提交一次。在这里，可能会导致同一批数据有重复处理的情况发生，从而无法达到exactly-once的语义效果。

**问题2：**
在<t2,t3>这一段挂掉的时间内，没有新的数据被接收，所以Spark Streaming的SocketReceiver适合用来充当Client侧而不是Server侧。SocketReceiver读取到的数据应该存在一个具有冗余备份机制的内存数据库或者缓存队列中，如Kafka。

在Master重启后，会再次主动创建Receiver，将Receiver派发到某一个特定的Executor之上。

如果Worker挂掉，分两种情况，第一种是普通的Worker，上面没有运行Receiver，因此不会造成数据丢失等情况，对结果没有影响；另一种是运行了Receiver的Worker节点，如果异常退出了，则存在数据丢失的可能，当我们从Kafka队列获取数据后，但没有在Spark Cluster中备份复制，当Worker重启之后，原来的数据就会丢失。

如果Driver挂掉，异常退出，再次重启会通过Checkpoint Data来恢复退出前的处理场景。也就是，Master的异常退出对于计算结果并无影响。

如果计算的结果保存在HDFS中，则可以达到exactly-once的处理效果，因此即便负责最终输出的Worker由于异常退出而重新恢复退出前的数据处理，因此写入了HDFS，因此对于HDFS写入策略也是覆盖性写入，所以最终结果不会受影响。

如果是写入了数据库，则计算结果可能有被重复写入的可能性，因此不能达到exactly-once的效果。

*关于exactly-once语义参考文章：[Kafka-Exactly-Once语义](https://www.codercto.com/a/19712.html)*