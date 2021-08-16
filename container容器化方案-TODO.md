在[leader设计思路](https://github.com/entertainment-venue/borderland/wiki/leader%E8%AE%BE%E8%AE%A1%E6%80%9D%E8%B7%AF)中提到在k8s蓝绿发布场景下，如果容器不能保证自己的id唯一，那么会导致shard的移动代价非常大，这块的解决方案需要更仔细的斟酌

1. 是否可以提前1比1的把shard划分到两个container下面，这两个哪个hb都可以
2. 也可以在borderland提供api，为shard做container的预分配，然后进入蓝绿切换模式：逐步把每个container的shard迁移到另一个集群上（以container为单位），这算是个工作流，感觉更合理些