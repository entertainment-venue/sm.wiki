整个borderland集群只有一个通过竞争得到的leader，负责开始点的shard拆分，各container的存活监控。

### leader需要做什么
leader发现没有shard的分配信息，需要做下分配，这种场景下采用数量均衡即可（或者 admin场景下直接手动构建映射关系，目前没有该试用场景）。这块引入另一个问题：映射关系在etcd中怎么存储，能够适应我们的shard管理？
1. shard预先拆分好，存储在某个etcd节点下面，shard本身的信息：id(通过service的md5得到 -> 同一个app不能被分配多遍)、app的service名称(服务发现，绑定公司级别的服务名，一般都可以通过配置中心获取app相关的信息，但不同公司不一样)
2. container作为属性设置到shard中，暂时没有需要单独提取某个container的所有shard的场景

leader做事情的流程：
1. 等待一会，等待的是需要参考etcd中keepalive中发送heartbeat请求的时间间隔(500ms)，所以给个3s差不多
2. 是否需要做一次全局shard分配，集群第一次启动会有这个问题，如果已经分配好，就等探活(shard和server两个维度)、和load异常探测(shard和server两个维度)
3. 2中描述的shard是作为数据存储节点，没有etcd中lease的概念，而container和shard的分配关系需要需要与shard的存活保持同生共死的关系，所以可能还是要有单独的节点标记任务占用关系，并于shard的lease绑定

上面提到的探活和load异常探测，目标都是临时节点(需要keepalive的)，这块的问题是：leader启动可以检查是否存在shard未分配的情况，未分配，就提前利用策略和存活container做好分配关系。基于这个分配关系，做探活和load异常探测。设想一个场景：
1. 分配关系建立完毕，也通过交互落实到所有container节点
2. 有个shard节点hb失效，导致etcd中该节点被清除掉
3. 探活的watch goroutine，启动开始watch接下来的event（其实已经丢失掉了刚才的shard节点的del event），即便参考LRMF，在监测分配状态之前提前存储下来revision，然后从这个revision开始watch，也可能有shard减少、增加带来的干扰，很难写出正确的程序。

上面的这个过程，证明leader做事情的流程有问题，技术决策需要重新考量。

把shard是否已经全部分配给健康的container的动作提出到goroutine中，与上面提到的探活和load异常检测并行。这样不会漏掉任何可能导致shard move的事件。但同时也会增加etcd负载。这个接下来的问题，我们假定watch的机制不会有任何多余的负载，但是周期提取所有shard验证container是否存在于当前的健康列表中，这样的操作暂时还没有办法屏蔽掉。为了简单起见，先按照这个设计做。过程如下：

1. 拿到所有存活的container
2. 所有的shard中container属性应该都属于1中提取的container
3. 发现shard没有归属，触发一次任务计算 -> 分配 -> 落实的过程

### leader怎么做上面的事情