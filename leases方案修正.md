# 问题
当前`shardKeeper`没有检查shard当前的lease是否已经过期，如果已经过期应该及时同步给app，drop掉当前shard，目前异步同步的周期是300ms。所以server和client针对shard是否可以继续运行不是完全一致的：
* boltdb写入失败，导致应该drop特定shard的信息没有给到sync goroutine，例如：在rb开始阶段，shard从当前guard到bridge转移的阶段，转移失败的shard，应该根据有效期下发失效信息给app，不能单纯依赖特定bridge消息的处理逻辑（处理中间应用可能重启，之后没有兜底逻辑做清除shard的动作）
* client在异常情况下继续处理shard，server在网络隔离场景，不能确定未来的某个时间点，所有当前guard的shard都将失效，所以不能安全的rb
# 方案
`sync`逻辑及时清除掉带有过期lease的shard，和cache一样，尽量及时做出反馈，在op保证服务器时钟在秒级别同步的情况，client端提前2s过期，防止server时钟慢的场景下，出现不一致，注意lease的一致性保证建立在时钟尽量一致的情况下。

server周期rb的goroutine中，当发现不需要shard move的时候，就针对当前guardlease做续约动作。server端的guard不做etcd节点的过期处理，防止逻辑改造过大，对线上服务稳定性造成影响。

这里涉及租约时效的长短问题，在论文中也有描述，针对shard位置不经常变更的场景，短租约增加一点client和server的交互开销，长租约有false sharing的问题。

这里的false sharing在分片场景不存在，是指当缓存需要被更新的时候，需要获取所有client的approval，其实大部分client针对这个file都不怎么访问，会引入额外的交互开销。

短租约的好处：
* 当client和etcd之间网络交互有问题，server针对分布在这个问题client上的分片的调整，需要等待lease过期，等待client本身保证shard停止运行
* 减少false sharing的开销，和3点一样，更快的感知，让client不在hold lease，服务端需要改cache，就需要问更多的client
* 减少server端的lease存储开销，lease是客户端主动申请的，server分配，这种场景，client结合使用频率和lease过期时间去新申请lease，短lease能够更加快速的帮助server回收空间

上面的第一点，是选择短lease的核心原因，尽快的服务恢复很重要。

开发中发现slicer中描述的lease操作过程涉及的时间段比想象中复杂。举个例子：
* bridge申请，30s
* 等待old guard迁移到bridge上，并放弃特定shard，为了避免因为client和etcd网络问题导致client感知不到bridge，等待下发给client的lease超时时间，目前设定是10s；但是不能比bridge有效期长，否则shard全部会停下来，其实这里的另一层一次是给server rb阶段的程序执行一段delays，程序应该尽可能保证进入下一阶段
* 颁发新的guard lease，15s
* 给app一个反应时间，5s，处理guard lease新增事件，让app进入到新的guard lease阶段，否则下发到boltdb中的shard带的新的lease，sync也同步不下去会有大量报错，不影响正确性
* server下发shard，同过http并发请求，网络延时不确定，但是两次rb是顺序的关系，不能异步处理

# 参考
[leases论文](https://web.stanford.edu/class/cs240/readings/89-leases.pdf)

[leases论文讲解](https://www.bilibili.com/video/BV1ef4y187yy/)
