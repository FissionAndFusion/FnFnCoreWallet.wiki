## 概述

这是一份协议说明——阐述Core Wallet与Light Wallet Service的信息交互方式，下文中将简称Core Wallet为Core，简称Light Wallet Service为LWS。协议将支持两种操作：

* LWS到Core的远程过程调用;
* LWS订阅Core的一个或多个主题（topic），并且每个主题对应不同的链上数据传输，随着时间的推移Core会将链上数据的状态变化通知到LWS;

###一般消息结构

Core与LWS通讯中将使用原始的socket来承载低级别的消息传输。其间传输的消息均为序列化为二进制的对象。每一个消息对象都包含名为`msg`的特殊字段用来指定消息类型，以及包含其他跟具体消息类型有关的字段。

~~Core和LWS必须默认忽略消息中的任何未知字段，同时~~LWS不得发送除协议中记录的字段之外的其他字段。Core端所有字段必须是可选的/可忽略的，以便与旧版本协议兼容。

### 建立协议连接

#### 消息：

* connect（LWS->Core）
  * session：string 用于尝试重新连接到已有的会话中
  * version：string 协议版本
* connected（Core->LWS）协议连接成功
  * session：string 会话标识字符串
* failed（Core->LWS） 协议连接失败
  * version：string Core支持的协议版本
#### 过程解释：

 这里约定socket底层TCP连接已经建立。

1. LWS发送`connect`消息;
2. Core判断是否支持LWS发来的协议版本，并检测LWS是否携带session信息，携带则判断session是否存在。如果这些验证通过就返回`connected`信息到LWS。
3. 如果Core不支持LWS发来的协议版本，则返回`falied`信息到LWS，同时携带一个Core当前支持的协议版本。
4. 然后LWS可以使用该协议版本重新尝试连接。

为了**直观的**表示，采用JSON作为消息的例子：

connect：

```json
{"msg": "connect", "session":"", "version":"100"}
```

connected：

```json
{"msg":"connected", "session":"19NXcV07bR87"}
```

failed：

```json
{"msg":"failed", "version": "1"}
```

### Heartbeats

#### 消息：

* ping
  * id：string 可选的字符串，用于与pong相关的标识符
* pong
  * id：string 可选的字符串，与ping携带的标识符相同

#### 过程解释：

在建立协议连接之后，Core和LWS任何一方都可以发送`ping`，发送方可以选择在消息中包含id字段。当另一方收到ping时，它必须立即响应pong消息。如果收到的ping消息包含id字段，则pong消息必须包含相同的id字段。

采用JSON直观表示：

ping：

```json
{"msg":ping", "id":""}
```

pong：

```json
{"msg":"pong", "id":""}
```

### 订阅管理

#### 消息：

* sub（LWS->Core） 订阅消息通道

  * id：string 此订阅的LWS标识符

  * name：string 订阅的名称（topic）

  * params：string 可选字符串，用于传递订阅参数，形式如同url的path部分

    ```url
    ?args1=1&args2=2
    ```

* unsub（LWS->Core） 取消订阅消息通道

  * id：string  `sub`时传递的LWS标识符

* nosub（Core->LWS）订阅失败

  * id：string `sub`时传递的LWS标识符
  * error：int8 可选整型，用于标识错误类型，0：未找到可用的订阅名

* ready（Core->LWS）订阅成功

  * id：string `sub`时传递的LWS标识符

#### 过程解释：

LWS可以通过向Core发送订阅管理相关的消息，实时获取自己感兴趣的消息流。消息流中的消息包括添加，更改（预留）和删除（预留）相关的消息。通过这些消息承载了LWS应跟踪的数据集。 

1. LWS向Core发送`sub`类型的消息，消息中包含代表本次订阅的标识符以及将要订阅的主题信息（topic name），有相同标识符和相同主题名的多次订阅会被Core合并为一次订阅。
2. 当Core收到`sub`消息并检查到自己拥有对应的发布主题（topic）时则返回`ready`消息到LWS，并作记录以准备给LWS发送与该topic相关的消息。
3. 当Core检查不到自己拥有对应的发布主题时则返回`nosub`消息，不作记录，不发送与该topic相关的消息。
4. LWS向Core发送`unsub`类型的消息，用于解除之前已经订阅成功的topic，解除之后，删除相关的记录，不再发送与该topic相关的消息。

sub：

```json
{"msg":"sub", "id":"1123581321", "name":"all-block", "params":"?num-on-one-publish=5"}
```

unsub：

```json
{"msg":"unsub", "id":"1123581321"}
```

nosub：

```json
{"msg":"nosub", "id":"1123581321", "error":0}
```

ready：

```json
{"msg":"ready", "id":"1123581321"}
```

### 数据消息

#### 消息：

#### 过程解释：

