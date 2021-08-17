
# cannyls

* storage for storing objects called "lumps" :
lump is basically just a key-value entry
The key has a fixed length (64 bits) and is assumed to have a relatively large size (eg, several MB)

* [cannyls-wiki](https://translate.googleusercontent.com/translate_c?depth=1&hl=en&pto=aue&rurl=translate.google.com&sl=auto&sp=nmt4&tl=en&u=https://github.com/frugalos/cannyls/wiki&usg=ALkJrhhpKu2JEHQZOn1ABBXdLV-mjUmYWA)


# API

* Put
* Get
* Delete
* DeleteRange
* PutWithOffset(not implemented)
* GetWithOffset(not implemented)
* CreateSnapshot
* DeleteSnapshot
* WriteRecord 


# Predictable and stable read/write latency:

*  One timefor GET/DELETE, twice for PUT
*  No background processes such as compaction
*  Bypasses the OS layer cache by direct I/O to eliminate


# Overview
![](https://user-images.githubusercontent.com/181413/47133147-5bd61a00-d2e2-11e8-9530-8d23b4fd883c.png)


# IO 流程

(1) Ask the data area allocator to allocate storage area for new lump data: O(log n)
(2) Register an entry (ID and data storage location) in the lump index: O(log n)
(3) Write lump data in the data area: WRITE ONCE
(4) Add PUT record to journal area: WRITE ONCE



# 存储结构

![](https://github.com/thesues/aspira/blob/master/doc/images/cannyls%20storage%20format.png)

# 内存结构

![](https://github.com/thesues/aspira/blob/master/doc/images/cannyls%20memory%20format.png)


# Allocator
![](https://github.com/thesues/cannyls-go/wiki/images/allocation.jpg)


# Data padding

存储一个长度为1025的object, 按照512对齐, 需要3个sector存储,
最后一个sector只存储了1一个字节, padding是511, (在最后一个sector的最后2个字节, 记录padding的值)

---

# 内存占用 

1,000,000 entreis

key :uint64
value:uint64

* JudyL(sequence number): 7MiB
* JudyL(random number):16MiB 
* google spp(c++) btree: 24MiB
* rust btree : 32MiB
* std(c++) btree: 56.9MiB



# 循环利用Journal区域

1. 记录journal的头和尾
2. 新增记录append到尾部, 然后再回到头
3. 在写入时, 从头部扫描50个record, 按照规则GC


# Snapshot功能(for raft replication)

![](https://user-images.githubusercontent.com/475224/82619394-b1436e80-9b8a-11ea-8a20-49d974a5f91b.jpg)


# 性能

Load时间: 1TB数据, 启动时间1分钟.
瓶颈在sort, 现在知道的是LSD, 启动时用双倍的内存, 
但是提升一个数量级的启动速度

小文件性能:
HDD: 1kB文件并发写入, iops: 600, 延迟25ms以内



其他性能测试工具:
https://github.com/thesues/kvbench


# aspira

如何实现raft group

* etcd raft library
* dgraph conn module(GRPC)

---


# aspira的WAL

* 正经的raft commit 和 apply 流程
* aspira的commit和apply流程


# aspira的WAL

```
Index => e.Entry
```

cannyls的64bit里面的前2个bit分为4个区域
```
a) 前2个bit为11, [11...Index] => data,消息类型(raft confChange, PutWithOffset), 对应代码 EntryMeta, 
b) 前2个bit为01, [01...Index] => data, 消息类型(Put)
c) 前2个bit为00, [.....Index]=> data, 消息类型, 对应apply
之后的数据
d) 前2个bit为10, [10...Index] => hardStart, raft协议要求
持久化的数据
```

# Put流程

![](https://github.com/thesues/aspira/blob/master/doc/images/aspira%20put.png)


# TODO

* Mon部分
* 迁移Raft Group






