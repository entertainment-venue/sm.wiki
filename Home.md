# 原因
通过提取shard和server维度的load数据，让shard在server上的分布更合理。

最早遇到这个问题是在调研mm2时，mm2作者基于kafka的group membership做到topic-partition-group粒度的任务在全集群等数量分配。感觉这个理念可以应用到我们内部系统上，所以做了[LRMF](https://github.com/entertainment-venue/LRMF)，试图把rebalance和任务分配的机制抽离到sdk中，让分配规则能够自定义。

再次遇到这个，是团队做延迟队列，遇到分片在消费者上的分布问题。以及我们内部不同业务逻辑的任务，不能分布在同一个执行节点的问题。

翻facebook的技术[blog](https://engineering.fb.com/)偶然看到对于[shard manager](https://engineering.fb.com/2020/08/24/production-engineering/scaling-services-with-shard-manager/)的描述，facebook通过9年的时间抽离独立的分片服务，迁移上百个业务场景到该服务，涉及到的container机器节点有10w+。基本能够确认这个想法的可实现性。

# 设计
fb的在blog的描述是梗概，但思路和系统需要支持的能力阐述的比较清晰，我们需要做的就是在更细粒度上做技术决策，当前这篇文章作为整理决策思路的地方，可能会比较随意的记录思考过程。

shard移动是核心能力，触发shard移动的来源可能有两个：
1. api，管理平台直接做的调整，允许人工干预
2. core，核心决策引擎根据收集上来的load数据，在application维度计算出来shard和server的对应关系。这里的server指的是container，目前CNCF基本是标配，且能够简化我们的shard计算策略，如果是各种服务混部的场景，互相干扰，不能在application维度作出最好的决策。

因为shard manager部署在一套集群上，上面提到计算在fb内部设计上百个application，计算发生在app维度，触发计算的点有几个：
1. server错误，例如：server机器挂了、网络不通，这些场景的先发现象就是heartbeat失败，报警出来，让op在管理平台作shard移动的决策。原因是，虽然网路不通但是很有可能还在工作，存在极端场景，shard本身的运转正常，只是与shard manager、etcd之间不能沟通，那么我们修复这个网络问题即可，不需要做shard移动，可能也不能通过shard manager做这个移动，只能停掉该container（走一下缩容和扩容的操作，也可以无差别做这个操作，杀错总比放过强）。
2. shard scale
3. shard和server的阈值监控是计算的关键来源，如果无差别计算所有，无效计算很多