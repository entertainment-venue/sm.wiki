# 来源
通过提取shard和server维度的load数据，让shard在server上的分布更合理。

最早遇到这个问题是在调研mm2时，mm2作者基于kafka的group membership做到topic-partition-group粒度的任务在全集群等数量分配。感觉这个理念可以应用到我们内部系统上，所以做了[LRMF](https://github.com/entertainment-venue/LRMF)，试图把rebalance和任务分配的机制抽离到sdk中，让分配规则能够自定义。

再次遇到这个，是团队做延迟队列，遇到分片在消费者上的分布问题。以及我们内部不同业务逻辑的任务，不能分布在同一个执行节点的问题。

翻facebook的技术[blog](https://engineering.fb.com/)偶然看到对于[shard manager](https://engineering.fb.com/2020/08/24/production-engineering/scaling-services-with-shard-manager/)的描述，facebook通过9年的时间抽离独立的分片服务，迁移上百个业务场景到该服务，涉及到的container机器节点有10w+。基本能够确认这个想法的可实现性。


