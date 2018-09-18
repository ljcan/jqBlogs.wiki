## 提高Shuffle操作reduce端的并行度

可以在调用 reduceByKey 或者 groupByKey 的时候传入一个参数指定 reduce 第二个stage 的并行度，这样shuffle之后每个task分配的数据不会很多，基本上解决了数据倾斜的问题，但是治标不治本。

## 随机 key 进行双重聚合

使用与 reduceByKey 或者 groupByKey 

实现步骤：
1. 首先对容易产生数据倾斜的 shuffle 操作的 key 进行标记打散（加前缀或者后缀）。
2. 实现局部聚合操作，即聚合 key 打散后的数据。
3. 去除标记（去掉前缀或后缀）。
4. 进行全局聚合。