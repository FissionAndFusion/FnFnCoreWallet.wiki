- Q. 启动multiverse的时候，为什么会报connect failed? <br>
  A. 需要参照[setup文档](https://github.com/FissionAndFusion/FnFnWallet-Miner/blob/master/doc/setup.md)安装并配置MySQL

- Q. 怎样让multiverse作为后台进程运行？ <br>
  A. 参考[issue3](https://github.com/FissionAndFusion/FnFnMvWallet-Pre/issues/3) 中的回复

- Q. 添加远程节点后，为什么multiverse listpeer看不到添加的远程节点？ <br>
  A. 被添加的远程节点需要在其对应的conf配置文件中添加一行listen配置

- Q. 配置完成MySQL后，查看日志，发现multiverse启动不成功的状况，怎么解决？ <br>
  A. 删除multiverse数据库中的表格，删除本地block文件夹下的dat文件，重启MySQL服务，这样就可以正常启动multiverse了。推荐退出multiverse服务用multiverse stop命令，降低一些数据损坏的概率。

- Q. multiverse miner一直在运行，但是长时间不出块，是什么原因？ <br>
  A. 暂时找不到原因，临时解决方案重启miner挖矿程序。不像是内存泄漏导致的原因，内存也没有一直在涨，日志磁盘也没满。

- Q. token这个概念是什么？<br>
  A. 可以理解为1个token等于1000000（一百万）个Coin的最小单位。如果按照BTC的理解的话，那么1个token等于1000000个cong。

- Q. 节点重置数据的步骤是什么？ <br>
  A. (1). 首先通过multiverse stop停止节点服务器 <br>
     
     (2). 登陆multiverse数据库，通过以下命令把table清除：<br>
```sql
         drop tables block, fork, transaction, txpool, unspent1, walletkey, wallettemplate, wallettx, delegate, enroll;
```
<br>
        (3). 删除节点本地区块文件  <br>
    
```sql
        rm -rf ~/.multiverse/block
```

- Q. 如果我是区块链零基础的学习者，那么对于FnFn链有什么推荐的入门资料？<br>
  A. 推荐[《精通比特币》](http://book.8btc.com/masterbitcoin2cn)，因为FnFn链大部分实现都是基于比特币的思想设计，从RPC命令行
中都可以看到其命令行的命名和用法甚至原理都与比特币核心钱包客户端bitcoin-cli非常相似。