# 压缩列表（zipList）
## 结构
压缩列表是列表键以及哈希键的底层实现之一。当列表键中的元素是较少量的整数值或者字符串长度较短的字符串的时候，redis就会使用压缩列表来实现列表键；如果哈希键中包含较少的键值对，并且每个键和值都是小整数值或者长度较短的字符串时，哈希键的底层实现就使用压缩列表。

压缩列表为了节省内存，整个列表使用一系列特殊编码的连续内存的连续性数据结构组成。对于整个压缩列表，主要由以下元素组成：
* zlbytes:记录整个压缩列表占用的内存字节数，在对列表重新分配内存时使用。
* zltail:记录列表尾节点距离列表起始地址有多少字节。
* zllen:记录压缩列表包含的节点数。
* entryX:实体节点，比如entry1,entry2.....。
* zlend:特殊值（0xFF:255）,用于标记压缩列表的末端。

整个压缩列表示意图如下：

![ziplist01](https://github.com/ljcan/jqBlogs/blob/master/redis_ziplist01.png)

在压缩列表中，每一个实体都由一个结构体组成，结构体结构如下：
```
/*
 * 保存 ziplist 节点信息的结构
 */
typedef struct zlentry {

    // prevrawlen ：前置节点的长度
    // prevrawlensize ：编码 prevrawlen 所需的字节大小
    unsigned int prevrawlensize, prevrawlen;

    // len ：当前节点值的长度
    // lensize ：编码 len 所需的字节大小
    unsigned int lensize, len;

    // 当前节点 header 的大小
    // 等于 prevrawlensize + lensize
    unsigned int headersize;

    // 当前节点值所使用的编码类型
    unsigned char encoding;

    // 指向当前节点的指针
    unsigned char *p;

} zlentry;
```
prevrawlen为前置节点的长度，只要我们知道当前节点的地址，就可以使用它知道前一节点的起始地址，压缩列表就是使用这一属性来对列表从后向前遍历的。prevrawlen根据前置节点所占的字节大小自身空间大小不同，以254为界，如果前一节点的大小小于254，那么prevrawlensize占用1个字节，如果大于等于254，那么prevrawlensize占用5个字节，其中5个字节中的前一个字节用来存储0xFF(十进制254)，后面四个字节来存储前一个节点所占的内存字节大小。

## 连锁更新（cascade update）
由于prevrawlen根据前一个节点所占的内存字节大小不同自身的内存不同，因此如果插入一个字节内存占用较大的节点，那么后面的一个节点的prevrawlen也许会发生改变，导致整个列表的部分节点地址需要发生修改，因此需要重新分配内存空间，这也叫做连锁更新。连锁更新操作的时间复杂度为O(N2)，不过发生连锁更新的几率比较低，首先，需要有多个连续的，内存位于250~253字节之间的节点，连锁更新才会发生；再者，如果连锁更新发生是重新分配内存的节点不是很多，那么对于整个列表的性能影响并不大，因此开发者无需担心连锁更新对于性能的影响。
