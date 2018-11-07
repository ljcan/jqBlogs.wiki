Hive缺少通常在update和insert类型的查询中使用到的对于列，行或者查询级别的锁支持。结合Zookeeper可以实现锁的功能，实现共享锁，独占锁等功能。

配置好Zookeeper集群，参考ZK官网配置，然后启动。

配置hive-site.xml文件：

```
<!--Hive集成Zookeeper实现锁功能 -->
	<property>
		<name>hive.zookeeper.quorum</name>
		<value>hadoop-senior.shinelon.com,hadoop-senior02.shinelon.com,hadoop-senior03.shinelon.com</value>
	</property>
	
	<property>
		<name>hive.support.concurrency</name>
		<value>true</value>
	</property>
```

可以使用 ```show locks```命令来查看当前的所有锁。

查看某一张表的锁信息：```show locks table_name extended;```

查看某个分区的锁信息：```show locks table_name partition() extended;```

创建一个显式锁：```lock table table_name exclusive;```

此时启动另一个hive会话，如果尝试操作该表则会被卡住或者报 cinflicting lock 异常。

对表进行解锁：```unlock table table_name;```

