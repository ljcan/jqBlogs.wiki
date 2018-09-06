## Yarn-Client模式

使用Yarn-Client模式提交作业，Driver会在本地启动，这时Driver会给Resourcemanager发送命令，申请启动AplicationMaster,这时RM（ResourceManager）启动NM(NodeManager)，会在其中一个NM中启动ApplicationMaster，然后AM发送命令使得每个NM启动executor进程，启动之后向Driver反向注册，之后Driver知道executor位置之后就会向它提交任务。

这时就会出现一个问题，Driver在本地启动，executor在另一台机器上启动，Driver提交任务需要网络传输，将task提交到YRAN上的executor中执行，因此有时短时间内进行大量的网络传输就会引起本地机器网卡流量激增。

不过，在一般情况下，测试会使用Yarn-Client模式提交，生产环境中不会使用这种方式来提交作用。

## Yarn-Cluster模式

使用Yarn-Cluster模式提交作业，Driver和Executor会在同一台机器上运行，即在Yarn集群上运行，因此提交任务不会产生大量的网络传输。RM会在一个NM上启动ApplicationMaster，即Driver进程。

yarn-client模式下，driver是运行在本地机器上的，spark使用的JVM的PermGen的配置，是本地的spark-class文件（spark客户端是默认有配置的），JVM的永久代的大小是128M，但是；在yarn-cluster模式下，driver是运行在yarn集群的某个节点上的，使用的是没有经过配置的默认设置（PermGen永久代大小），82M。

spark-sql，它的内部是要进行很复杂的SQL的语义解析、语法树的转换等等，特别复杂，在这种复杂的情况下，如果说sql本身特别复杂的话，很可能会比较导致性能的消耗，内存的消耗。可能对PermGen永久代的占用会比较大。

所以，此时，如果对永久代的占用需求，超过了82M的话，但是呢又在128M以内；就会出现如上所述的问题，yarn-client模式下，默认是128M，这个还能运行；如果在yarn-cluster模式下，默认是82M，就有问题了。会报出PermGen Out of Memory error log。
