重读：https://engineering.fb.com/2020/08/24/production-engineering/scaling-services-with-shard-manager/ ，找一些可能实现的点子，发现下面这段话：

_Applications adopting this sharding approach often need certain shard management capabilities in order to operate reliably at scale. The most basic one is the ability to failover. In the event of a hardware or software failure, the system can divert client traffic away from failed servers and may even need to rebuild impacted replicas on healthy servers. In large data centers, there is always planned downtime for servers to perform hardware or software maintenance. The shard management system needs to ensure that each shard has enough healthy replicas by proactively moving replicas away from servers to be taken down if deemed necessary._

_Additionally, the possibly uneven and ever-changing shard load requires load balancing, meaning the set of shards each server hosts must be dynamically adjusted to achieve uniform resource utilization and improve overall resource efficiency and service reliability. Finally, the fluctuation of client traffic requires shard-scaling, where the system dynamically adjusts replication factor on a per-shard basis to ensure its average per-replica load stays optimal._

上面的话有个点：
* failover，把流量从失败的分片划拨到健康的分片replica上。失败的判断是有依据的（etcd session维持失败，与etcd之间的不通，其他外部client访问的失败，需要下游client端做处理）。干扰流量这个需要把特定shard所在机器做变更，在client中开发特定的路由相关逻辑。
* load balancing，解决shard自身的负载（增加replica or 拆分shard），解决shard给单机带来的负载

_On top of the above primitives, Shard Manager constructs a high-level shard move protocol, illustrated below. Shard Manager decides to move a shard from server A, which is highly loaded, to the more lightly loaded server B to balance load. First, Shard Manager makes a drop_shard call to server A and waits for it to succeed. Second, it makes an add_shard call to server B. This protocol provides an at-most-one-primary guarantee._

上面的话有个点：
* 允许分片应用的分片有状态转移过程，目前sm的设计中只有成功失败，并且要求这个过程快速完成，才能不影响本次rb的质量。这样会限制想要使用分片能力的应用的类型，是这个值得考量的点。

_On top of the above primitives, Shard Manager constructs a high-level shard move protocol, illustrated below. Shard Manager decides to move a shard from server A, which is highly loaded, to the more lightly loaded server B to balance load. First, Shard Manager makes a drop_shard call to server A and waits for it to succeed. Second, it makes an add_shard call to server B. This protocol provides an at-most-one-primary guarantee._

上面的话有个点：
* 允许分片应用的分片有状态转移过程，目前sm的设计中只有成功失败，并且要求这个过程快速完成，才能不影响本次rb的质量。这样会限制想要使用分片能力的应用的类型，是这个值得考量的点。

_Shard Manager supports spreading shard replicas across configurable fault domains, for instance, data center buildings for regional applications and regions for global applications._

上面的话有个点：
* 错误域是个新概念，最近看到kafka双机房方案的时候，了解到单机/单机房容灾就是所谓的fault domains，这块也是一个值得花费精力和生产对其的技术点（tidb中也有类似的zone的概念），主要是允许单shard能够replica到多个域，灾难发生的时候，能够有优先级的进行降级。

_Applications link the Shard Manager library, which provides server membership and liveness check transparency via connection to ZooKeeper. Applications implement the shard state transition interface and are instructed by Shard Manager Scheduler for state transitions. Applications can measure and expose dynamic load information, which is collected by Shard Manager Scheduler._

上面有个点：
* sm可以管理更多的etcd集群，在client和etcd集群之间进行划分，在client接入数量上实现可扩展，不用重新部署一套sm的情况下。

再读一遍的感受是：感觉很多blog中蜻蜓点水的点都比较难实现，但在实际应用中又比较重要，犯愁。。。继续补充更多能力进来，同时简化接入成本。