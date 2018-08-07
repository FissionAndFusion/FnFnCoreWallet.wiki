- Q. 启动multiverse的时候，为什么会报connect failed? <br>
  A. 需要参照[setup文档](https://github.com/FissionAndFusion/FnFnWallet-Miner/blob/master/doc/setup.md)安装并配置MySQL

- Q. 怎样让multiverse作为后台进程运行？ <br>
  A. 参考[issue3](https://github.com/FissionAndFusion/FnFnMvWallet-Pre/issues/3) 中的回复

- Q. 添加远程节点后，为什么multiverse listpeer看不到添加的远程节点？ <br>
  A. 被添加的远程节点需要在其对应的conf配置文件中添加一行listen配置