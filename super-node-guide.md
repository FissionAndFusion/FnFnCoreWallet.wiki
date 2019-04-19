# 超级节点用户指南

## 超级节点简介
---
关于超级节点的描述可以在wiki[主页](https://github.com/FissionAndFusion/FnFnCoreWallet/wiki)上参考超级节点的描述或者参考白皮书

## 背景

超级节点是为了支撑FnFn无限分叉的目标而诞生的水平扩展的集群技术，以分散DPoS节点为子分支出块花费的计算与存储的压力。不然，白皮书上FnFn的无限分叉就是不切实际的幻想。

## 网络拓扑结构

超级节点集群是以DPoS节点为根节点（Root Node）的树状集群拓扑结构， 树干和叶子节点是管理各自分支的分支节点（Fork Node），以级联的方式接入
DPoS节点。

## 通信协议

既然超级节点是集群方案，那么超级节点集群通信就需要通信协议， 集群内部通信需要依靠[Dbp协议](https://github.com/FissionAndFusion/FnFnCoreWallet/wiki/Socket%E6%8E%A5%E5%8F%A3%E5%8D%8F%E8%AE%AE)进行通信， Dbp协议是基于Socket的基础上设计的二进制协议，二进制的交换格式采用Google的protobuf生成。 设计为二进制主要考虑是传输性能， 因为节点之间的区块等大量信息需要同步。

## 集群搭建步骤

##### DPoS根节点搭建

集群的根节点必须是DPoS节点，而且根节点必须优先运行启动。可以把根节点简单看做是Master节点， Fork节点是Slave节点。 

（1） 配置DPoS根节点

运行 luashell exec new 0 0 500000000 
等程序执行完毕返回到终端，现在DPoS节点开始运行工作，然后再运行以下命令停止DPoS节点
luashell stop 0 0 
这样DPoS节点就停止了。为什么要停止？ 因为默认创建的DPoS节点是没有关于超级节点的相关配置的，我们必须添加超级节点的配置重新启动才能生效。

```conf
enablesupernode
dbplisten
dbpport=6815
dbpallowip=*.*.*.*
```
- 第一行表示打开超级节点的功能开关
- 第二行表示启动dbp服务端口监听
- 第三行指定dbp的监听端口（连接端口）
- 第四行指定dbp允许接入的IP白名单，以模式匹配来指定网段和特定IP

添加完毕配置以后，运行以下命令重新启动DPoS节点：
luashell exec run 0 0

##### Fork节点搭建

