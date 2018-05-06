**一、配置服务端**
在spark-env.sh中配置指定日志存储的文件URL：
SPARK_HISTORY_OPTS=-Dspark.history.fs.logDirectory=hdfs://hadoop-senior.shinelon.com:8020/user/shinelon/spark/eventsLogs/

**二、配置客户端**
在spark-defaults.conf文件中配置：
spark.eventLog.enabled           true

spark.eventLog.dir               hdfs://hadoop-senior.shinelon.com:8020/user/shinelon/spark/eventsLogs/

spark.eventLog.compress          true

配置好之后通过命令： sbin/start-history-server.sh 启动

HistroyServer的web UI页面的端口号为18080