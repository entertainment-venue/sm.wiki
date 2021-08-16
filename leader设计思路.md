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
在开发leader的watch load逻辑时，遇到一些较细粒度的问题

监控shard负载状况，可以有以下几种事件：
1. 新增：container给某个shard做保活，第一次创建的节点不关注它的load信息，此类事件可以忽略
2. 更新：同上，不同点在于load的变化可能超出阈值，需要做shard move，阈值需要从spec中读取，这块可能涉及jsonpath或者规则引擎的事情
3. 删除：可能是app升级重启服务导致的，所以这个事件需要等待一个spec中估算的重启时间，之后监测节点是否存在，不存在可以触发shard move；因为也可能是container下线导致的，这种情况在这块或者shard健康分配的goroutine也可以探测出来

load的探测是在当前的goroutine中直接做，还是扔到队列中，让专门负责处理这个的多个goroutine做？  
随着shard数量增加，这块的事件可能处理不过来，会单独做一个goroutine池负责处理leader甩出来的工作，这个池子只有一个工作就是根据event的情况判断，是否需要做一次全局的shard位置决策。这块区分几个场景：
* 正在一次shard分配中，进入到这个池子的event，并最终决定需要触发shard分配这个事情会保留在一个变量中，注意不是一个队列中，因为计算是全部shard的，只要知道需要做一次即可
* 如果不在shard分配中，就可以直接进入到计算分配阶段

在非容器化场景下，shard的变更相对container会比较频繁。但k8s场景下，container的唯一标记不一定能够保持，例如：  
假设我用LRMF一样的设定：ip + 端口，将来引入k8s的蓝绿发布模式，ip和端口如果变化，那么相当于shard要集体移动一次，然后再移动回来，对于业务的影响较大，所以这肯定不行。或者我们换个角度，borderland提前准备好插槽，保证至少一个container处理这个插槽对应的shard即可，也就是说我们抽象container的概念。
