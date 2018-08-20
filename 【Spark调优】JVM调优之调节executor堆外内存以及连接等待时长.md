# Spark-JVM调优

## executor堆外内存

  有时候，如果你的spark作业处理的数据量特别特别大，几亿数据量；然后spark作业一运行，时不时的报错，shuffle file cannot find，executor、task lost，out of memory（内存溢出）；

  可能是说executor的堆外内存不太够用，导致executor在运行的过程中，可能会内存溢出；然后可能导致后续的stage的task在运行的时候，可能要从一些executor中去拉取shuffle map output文件，但是executor可能已经挂掉了，关联的block manager也没有了；所以可能会报shuffle output file not found；resubmitting task；executor lost；spark作业彻底崩溃。

  上述情况下，就可以去考虑调节一下executor的堆外内存。也许就可以避免报错；此外，有时，堆外内存调节的比较大的时候，对于性能来说，也会带来一定的提升。

  每个executor的task在进行shuffle时会生成一系列file提供给下一个stage的task使用，同时还会将这些file的信息发送给Driver的SparkContext总的MapOutputTracker。当下一个stage的task需要用到上一个stage的file时，首先会去Driver的MapoutputTracker中获取shuffle产生的file文件的地址，即使拿到了地址信息，但是由于上一个executor由于堆外内存不足，发生OOM，这时就会导致executor崩溃，这时这个executor的blockmanager也会丢失，也就是file文件丢失，此时就是出现shuffle file not found...，resubmit task，这样反复提交，反复挂掉，最终导致整个Spark作业崩溃。

  这时可以通过配置参数--conf spark.yarn.executor.memoryOverhead来调节executor堆外内存的大小防止OOM。

  spark-submit脚本里面，去用--conf的方式，去添加配置；一定要注意！！！切记，不是在你的spark作业代码中，用new SparkConf().set()这种方式去设置，不要这样去设置，是没有用的！一定要在spark-submit脚本中去设置。

  spark.yarn.executor.memoryOverhead（看名字，顾名思义，针对的是基于yarn的提交模式）

  默认情况下，这个堆外内存上限大概是300多M；后来我们通常项目中，真正处理大数据的时候，这里都会出现问题，导致spark作业反复崩溃，无法运行；此时就会去调节这个参数，到至少1G（1024M），甚至说2G、4G

  通常这个参数调节上去以后，就会避免掉某些JVM OOM的异常问题，同时呢，会让整体spark作业的性能， 得到较大的提升。

## 连接等待时长

  处于垃圾回收过程中，所有的工作线程全部停止；相当于只要一旦进行垃圾回收，spark / executor停止工作，无法提供响应。

  通过数据本地化可以知道，每个executor在运行task时会拉取与自己关联的BlockManager去拉取数据，如果本地BlockManager没有的话，那么会通过TransferService去远程连接其他executor的BlcokManager中去拉取数据。这时会尝试建立连接拉取数据。由于GC时Spark工作线程停止，无法建立网络连接，此时如果超过默认的网络连接时长60s，那么就会宣告失败。这时可能会碰到某某file。一串file id。uuid（dsfsfd-2342vs--sdf--sdfsd）。not found。file lost。等错误。

  报错几次，几次都拉取不到数据的话，可能会导致spark作业的崩溃。也可能会导致DAGScheduler，反复提交几次stage。TaskScheduler，反复提交几次task。大大延长我们的spark作业的运行时间。

  可以使用--conf spark.core.connection.ack.wait.timeout参数来调节大小，切点，该参数也是通过spark-submit提交方式来配置 ，不能在程序中通过SparkConf来配置。
