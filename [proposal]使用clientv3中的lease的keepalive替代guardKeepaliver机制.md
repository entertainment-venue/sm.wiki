# 分析
先贴下代码：https://github.com/tikv/pd/blob/master/server/election/lease.go

初衷是想要尽量利用etcd的client中现存的方法，可以看下：https://github.com/etcd-io/etcd/blob/main/client/v3/lease.go

这里说下当前机制：
1. 每个分片应用都有一个goroutine负责，这个goroutine会不断给自己的guard lease续约，shardkeeper通过watch处理续约的event