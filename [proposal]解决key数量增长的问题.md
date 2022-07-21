# 分析
https://docs.pingcap.com/zh/tidb/dev/partitioned-table

大概有range、list、hash几种方式，接入方根据需要选择，可以映射到sm的场景，记得之前提到过一个具体的case：饿了么/美团的订单派送系统，根据地理范围划分出很多空间，这个空间可以让配送效率最高，具体怎么做到是别的问题，我们这里关注的是，这么多空间是独立被调度的，每个空间在技术层面会配置上线程、进程资源（数量可能是一个，也可能是若干），这块就是典型的分片场景，我们这里主要关注空间数量的量级，我们先聊下量级会带来什么问题：
> 10+的量级肉眼就能管理，给管理者带来的心智负担很小，这种情况也不需要配套的提效工具（例如：平台、cli）；存储在etcd的shard中，最多10+shard，目前的rebalance逻辑不会耗时过长，期望是1s的时间内能够完成判断。

> <1000的量级，肉眼不能管理，需要配套的提效工具；存储在etcd中的shard数量大幅增加，提取速度或者运算速度逼近阈值（不能尽快的得到rb结果，导致系统容错效率低），仍能勉强工作，也证明系统架构调整的时机到了。

> 100w or 1000w的量级，这么多的分片元数据如果每次rb都需要拿到内存里，或者常驻在内存中，在耗时和灾难恢复的时候都是很大的成本。我们要通过设计手段尽可能的使用更小的元数据管理更多的数据，参考tidb中region的设计，不过值得思考的是，单个分片应用真的需要巨量的分片元数据吗？答案是很常见，一个分布式存储管理几十T的数据很常见。这也是sm想要突破的瓶颈点，分片管理尽可能的多，适应足够多的场景。

https://redis.io/docs/reference/cluster-spec/

redis也有分片的概念，每个分片是存储数据的单元，但是redis没有region的概念，而是提供固定数量的slot（1 - 16384），内置hash算法将key映射到特定的整数，这些slot被预先分配在不同的redis分片上，达到load banance的目的。可以和tidb中的做个映射，region相当于slot，区别在于region的实体是数据文件，slot只是代表能够映射到这个数字的key都存在于当前的redis分片上。redis cluster也会通过slot的迁移，做负载均衡，也会给每个master分片做replica来分摊读容量。

https://pingcap.com/zh/blog/placement-driver

https://pingcap.com/zh/blog/pd-scheduler

https://pingcap.com/zh/blog/lease-read

https://pingcap.com/zh/blog/optimizing-raft-in-tikv

https://zhuanlan.zhihu.com/p/25574778

https://docs.pingcap.com/zh/tidb/dev/high-concurrency-best-practices

https://pingcap.com/zh/blog/tidb-internal-3

https://docs.pingcap.com/zh/tidb/dev/massive-regions-best-practices

PD是唯一我知道的go写的元数据开源存储项目，所以看了一些技术文章，都列在上面了。支撑100w+的分片在PD场景有两个挑战：
1. region leader粒度的heartbeat
2. 巨量region的存储，这块会影响到leader切换的速度

PD在存储场景下的挑战肯定更多，映射到SM，我这边现阶段，主要关注就是上面两个问题的处理方案。所以，开始撸PD在存储这块的代码，针对2，我们可以也看看GFS论文中提到单master节点可以做到以下几点：
1. 单机磁盘存储所有数据分布信息
2. 通过类raft算法，同步数据到多数节点，做容错机制
3. 内存内部存储磁盘数据映射，通过数据结构的变化，提供高并发的API给外部系统

所以，上面的挑战是在受限的架构下要处理的，PD的blog中有以下的描述：
> 切换 PD Leader 的速度慢

> PD 需要将 Region Meta 信息持久化在 etcd 上，以保证切换 PD Leader 节点后 PD 能快速继续提供 Region 路由服务。随着 Region 数量的增加，etcd 出现性能问题，使得 PD 在切换 Leader 时从 etcd 获取 Region Meta 信息的速度较慢。在百万 Region 量级时，从 etcd 获取信息的时间可能需要十几秒甚至几十秒。

> 因此从 v3.0 版本起，PD 默认开启配置项 use-region-storage，将 Region Meta 信息存在本地的 LevelDB 中，并通过其他机制同步 PD 节点间的信息。

从PD代码上来看，etcd的region信息获取是要走整个gRPC网络传输的，即便etcd leader接受请求，并通过client从当前机器获取kvs，PD优化的方式是这部分region的数据直接存储PD leader的本地goleveldb中，单独写同步逻辑，做容灾方案。原理上，性能提升很大，但耗时缩减的量级不确定能从十几秒降低到多少。

针对上面挑战提到的1，内存map写入，异步刷新到leveldb中，etcd方案是通过client写入etcd server，这块也会有性能提升。
# 决策
SM需要支持百万级分片的管理。

护城河的建立，通用的分片服务对于技术决策者来说，有几个关键的考量点：
* 分片分配策略是否丰富或者说把业界的相关策略收拢进来（抱团取暖其实挺关键的，没有贬义），分片策略主要作用：容灾、均衡负载、特定应用场景支持（这块下面聊）
* 分片支持的量级有多大，这块会和应用场景绑定在一起，越高越好

百万分片场景，我见过的就tikv，这么大量的分片，应用只能通过特定的方式去定位，分片中一定是存有数据，这个数据你可以无规则随便访问，但这种应用没实际意义，所以肯定按照特定规则访问，例如：单条、范围这种，也可能我自己想象力有上限。

最近这段时间一直纠结在利用分片服务支持存储服务的case上，当然分片服务可以做这件事，但存储相对于分片是更具体的领域问题，这个领域的壁垒在现阶段天生就带有巨量、高性能、高可用等因素。支持巨量分片是一个交叉点，那么之后其实应该是在应对不同领域问题，产生的基于分片管理的一些特定技术方案。

在我们的场景，分片是具体的，研发可以感知的存在，有上文中提到的数量少这个特点，排除掉存储场景的干扰，计算任务这个维度是否存在巨量分片的场景呢？理论上是存在的，SM中逐个存储巨量分片可以，但目前对于分片和资源的监控方式，是不可行的，一个rb计算要花很久。