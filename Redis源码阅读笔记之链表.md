## 链表结构

**单个节点结构**

由adlist.h/listNode结构体组成，包括指向前一个节点的指针，后一个节点的指针以及可以访问当前值。因此多个节点组成一个双向链表。
```
/*
 * 双端链表节点
 */
typedef struct listNode {

    // 前置节点
    struct listNode *prev;

    // 后置节点
    struct listNode *next;

    // 节点的值
    //链表节点使用void*指针来保存，因此可以保存各种类型的值（多态）
    void *value;

} listNode;
/*
 * 双端链表迭代器
 */
typedef struct listIter {

    // 当前迭代到的节点
    listNode *next;

    // 迭代的方向
    int direction;

} listIter;
```
![redis05](https://github.com/ljcan/jqBlogs/blob/master/redis05.png)
使用adlist.h/list来组成多个链表，这个结构体提供了访问链表的头结点和尾节点的指针，还有计数器len，并且还有操作链表的其他API。并且头结点的前指针以及尾节点后指针指向null。源码如下：
```
/*
 * 双端链表结构
 */
typedef struct list {

    // 表头节点
    listNode *head;

    // 表尾节点
    listNode *tail;

    // 节点值复制函数
    void *(*dup)(void *ptr);

    // 节点值释放函数
    void (*free)(void *ptr);

    // 节点值对比函数
    int (*match)(void *ptr, void *key);

    // 链表所包含的节点数量
    unsigned long len;

} list;
```
![redis06](https://github.com/ljcan/jqBlogs/blob/master/redis06.png)