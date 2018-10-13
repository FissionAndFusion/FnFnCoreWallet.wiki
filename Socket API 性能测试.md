## 环境配置

1. 下载[Apache JMeter](http://jmeter.apache.org/download_jmeter.cgi)

2. 安装[jmeter-plugins-manager](https://jmeter-plugins.org/install/Install/)

3. 启动jmeter，点击菜单：Optins>Plugins Manager，在打开的插件管理器中安装一下插件：

   * TCP Protocol Support
   * 3 Basic Graphs
   * 5 Additional Graphs
   * Composite Timeline Graph
   * Distribution/Percentile Graphs
   * Filter Results Tool
   * Synthesis Report

4. 克隆DBPMsg项目到本地。

   ```shell
   git clone git@github.com:FissionAndFusion/DBPMsg.git
   ```

5. 使用jmeter打开DBPMsg中的dbp-lws.jmx。

6. 使用JetBrians IDEA打开DBPMsg/DbpLws下的工程，单击菜单Build>Build Artifacts生成DbpLws.jar。![](/home/gaoc/workbench/FnFnMvWallet-Pre.wiki/img/jmeter0.png)

7. 设置jmeter加载DbpLws.jar，如图：![](/home/gaoc/workbench/FnFnMvWallet-Pre.wiki/img/jmeter1.png)

## 测试过程

1. 由于jmeter TCP测试模块限制，需修改FnFnCoreWallet源码，在CDbpClient类的WriteMessageToSendStream()函数中加入以下代码：

   ```c
   char c = '\n';
   ssSend.Write((char *)&c, sizeof(char));
   ```

   ![](/home/gaoc/workbench/FnFnMvWallet-Pre.wiki/img/jmeter2.png)

2. 重新编译FnFnCoreWallet，并运行multiverse进程。

3. 在jmeter中设置multiverse的测试地址和端口：![](/home/gaoc/workbench/FnFnMvWallet-Pre.wiki/img/jmeter3.png)

4. 设置启动线程数目，jmeter中每用户将单独使用一线程，并在该线程中循环收发数据：![](/home/gaoc/workbench/FnFnMvWallet-Pre.wiki/img/jmeter4.png)

5. 点击工具栏的播放按钮即可进行测试、点击扫帚按钮可以清除上一次测试结果。![](/home/gaoc/workbench/FnFnMvWallet-Pre.wiki/img/jmeter5.png)