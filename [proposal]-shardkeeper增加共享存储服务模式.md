当分片应用部署在k8s中时，本地的shard.db文件成为阻碍，问题是什么呢？

deployment模式的pod（管理无状态应用），在重新发布后会删除本地数据文件，会造成sm重新进行分片分配。statefulset模式的pod可以解决这个问题，但涉及到环境变量设置的时候有一定限制，能解决掉，但是这个事件让我重新考量shardkeeper的技术方案。

为了不过度干扰分片应用的部署方案，决定把shard的位置信息存入etcd，每次重启会从etcd加载自己的shard信息。

代码如下：

https://github.com/entertainment-venue/sm/commit/95ba0b20d4519b42094b12ffd9a041257fe85e2b

方案上就不画架构图作秀了，内存map + etcd持久存储，保证etcd存储的是app中的状态即可（在重启场景下能够获取最近的shard），先让app开始干活，然后标记etcd，最后修改内存内部的disp状态。内存内部状态不更新，会不断下发给app和etcd。