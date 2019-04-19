# 超级节点用户指南

## 超级节点简介
---
关于超级节点的描述可以在wiki[主页](https://github.com/FissionAndFusion/FnFnCoreWallet/wiki)上参考超级节点的描述或者参考白皮书

## 背景

超级节点是为了支撑FnFn无限分叉的目标而诞生的水平扩展的集群技术，以分散DPoS节点为子分支出块花费的计算与存储的压力。不然，白皮书上FnFn的无限分叉就是不切实际的幻想。

## 网络拓扑结构

超级节点集群是以DPoS节点为根节点（Root Node）的树状集群拓扑结构， 树干和叶子节点是管理各自分支的分支节点（Fork Node），以级联的方式接入
DPoS节点。

## 内部通信协议

既然超级节点是集群方案，那么超级节点集群通信就需要通信协议， 集群内部通信需要依靠[Dbp协议](https://github.com/FissionAndFusion/FnFnCoreWallet/wiki/Socket%E6%8E%A5%E5%8F%A3%E5%8D%8F%E8%AE%AE)进行通信， Dbp协议是基于Socket的基础上设计的二进制协议，二进制的交换格式采用Google的protobuf生成。 设计为二进制主要考虑是传输性能， 因为节点之间的区块等大量信息需要同步。

