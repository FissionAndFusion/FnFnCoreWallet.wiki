## 概述

DBP（Distributed BLOB Protocol）是FnFnCoreWallet用于与外部服务进行二进制消息通信的协议。DBP协议参考MeteorJS项目的DDP协议进行设计，并采用Google推出的ProtoBuf作为数据交换格式。本文主要通过阐述FnFnCoreWallet与Light Wallet Service的交互来解释该协议的细节，下文中将简称FnFnCoreWallet为Core，简称Light Wallet Service为LWS。协议将支持以下两种操作：

* LWS订阅Core的一个或多个主题（topic），并且每个主题对应不同的链上数据传输，随着时间的推移Core会将链上数据的状态变化通知到LWS;
* LWS到Core的远程过程调用;

## 一般消息结构

Core与LWS通讯中将使用原始的socket来承载低级别的消息传输。其间传输的消息均为序列化为二进制的对象。每一个消息对象都包含名为`msg`的特殊字段用来指定消息类型，以及包含其他跟具体消息类型有关的字段。每条消息对应的二进制对象在传输过程中都会在头部附一个4字节（32位）的数据长度描述，用于接收端正确接收完整数据：`[数据长度|msg二进制对象序列]`。

~~Core和LWS必须默认忽略消息中的任何未知字段，同时~~LWS不得发送除协议中记录的字段之外的其他字段。Core端所有字段必须是可选的/可忽略的，以便与旧版本协议兼容。

### 消息类型

| 消息类型  | 发送方   | 接收方   | 说明                               |
| --------- | -------- | -------- | ---------------------------------- |
| CONNECT   | LWS      | Core     | 建立协议连接                       |
| CONNECTED | Core     | LWS      | 协议连接成功                       |
| FAILED    | Core     | LWS      | 协议连接失败                       |
| PING      | LWS/Core | Core/LWS | ping                               |
| PONG      | LWS/Core | Core/LWS | pong                               |
| SUB       | LWS      | Core     | 订阅消息通道                       |
| UNSUB     | LWS      | Core     | 取消订阅消息通道                   |
| NOSUB     | Core     | LWS      | 订阅失败                           |
| READY     | Core     | LWS      | 订阅成功                           |
| ADDED     | Core     | LWS      | 与主题业务相关的具体对象的新增操作 |
| CHANGED   | Core     | LWS      | 修改对象（作为预留的消息类型）     |
| REMOVED   | Core     | LWS      | 删除对象（作为预留的消息类型）     |
| METHOD    | LWS      | Core     | 远程过程调用请求                   |
| RESULT    | Core     | LWS      | 远程过程调用结果                   |

`dbp.msg.proto`

```protobuf
syntax = "proto3";

package dbp;
enum Msg
{
	CONNECT = 0;
	CONNECTED = 1;
	FAILED = 2;

	PING = 3;
	PONG = 4;

	SUB = 5;
	UNSUB = 6;
	NOSUB = 7;
	READY = 8;

	ADDED = 9;
	CHANGED = 10;
	REMOVED = 11;

	METHOD = 12;
	RESULT = 13;
}
```



## 建立协议连接

### 消息：

* connect（LWS->Core）
  * session：string 用于尝试重新连接到已有的会话中
  * version：string 协议版本
  * client：string 客户端类别
* connected（Core->LWS）协议连接成功
  * session：string 会话标识字符串
* failed（Core->LWS） 协议连接失败
  * version：string Core支持的协议版本
### 过程解释：

 这里约定socket底层TCP连接已经建立。

1. LWS发送`connect`消息;
2. Core判断是否支持LWS发来的协议版本，并检测LWS是否携带session信息，携带则判断session是否存在。如果这些验证通过就返回`connected`信息到LWS。
3. 如果Core不支持LWS发来的协议版本，则返回`falied`信息到LWS，同时携带一个Core当前支持的协议版本。
4. 然后LWS可以使用该协议版本重新尝试连接。

`dbp.connect.proto`

```protobuf
syntax = "proto3";

package dbp;
import "dbp.msg.proto";
message Connect
{
    Msg msg = 1; //Msg::CONNECT
    string session = 2;
    int32 version = 3;
    string client = 4;
}
```

`dbp.connected.proto`

```protobuf
syntax = "proto3";

package dbp;
import "dbp.msg.proto";
message Connected
{
    Msg msg = 1;
    string session = 2;
}
```

`dbp.failed.proto`

```protobuf
syntax = "proto3";

package dbp;
import "dbp.msg.proto";
message Failed
{
    Msg msg = 1;
    int32 version = 2;
}
```

## Heartbeats

### 消息：

* ping
  * id：string 可选的字符串，用于与pong相关的标识符
* pong
  * id：string 可选的字符串，与ping携带的标识符相同

### 过程解释：

在建立协议连接之后，Core和LWS任何一方都可以发送`ping`，发送方可以选择在消息中包含id字段。当另一方收到ping时，它必须立即响应pong消息。如果收到的ping消息包含id字段，则pong消息必须包含相同的id字段。

采用JSON直观表示：

`dbp.ping.proto`

```protobuf
syntax = "proto3";

package dbp;
import "dbp.msg.proto";
message Ping
{
    Msg msg = 1;
    string id = 2;
}
```

`dbp.pong.proto`

```protobuf
syntax = "proto3";

package dbp;
import "dbp.msg.proto";
message Pong
{
    Msg msg = 1;
    string id = 2;
}
```

## 订阅管理

### 消息：

* sub（LWS->Core） 订阅消息通道

  * id：string 此订阅的LWS标识符

  * name：string 订阅的名称（topic）

  * ~~params：string 可选字符串，用于传递订阅参数，形式如同url的path部分~~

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

### 过程解释：
LWS可以通过向Core发送订阅管理相关的消息，实时获取自己感兴趣的消息流。消息流中的消息包括添加，更改（预留）和删除（预留）相关的消息。通过这些消息承载了LWS应跟踪的数据集。 

1. LWS向Core发送`sub`类型的消息，消息中包含代表本次订阅的标识符以及将要订阅的主题信息（topic name），有相同标识符和相同主题名的多次订阅会被Core合并为一次订阅。
2. 当Core收到`sub`消息并检查到自己拥有对应的发布主题（topic）时则返回`ready`消息到LWS，并作记录以准备给LWS发送与该topic相关的消息。
3. 当Core检查不到自己拥有对应的发布主题时则返回`nosub`消息，不作记录，不发送与该topic相关的消息。
4. LWS向Core发送`unsub`类型的消息，用于解除之前已经订阅成功的topic，解除之后，删除相关的记录，不再发送与该topic相关的消息。

`dbp.sub.proto`

```protobuf
syntax = "proto3";

package dbp;
import "dbp.msg.proto";
message Sub
{
    Msg msg = 1;
    string id = 2;
    string name = 3;
}
```

`dbp.unsub.proto`

```protobuf
syntax = "proto3";

package dbp;
import "dbp.msg.proto";
message Unsub
{
    Msg msg = 1;
    string id = 2;
}
```

`dbp.nosub.proto`

```protobuf
syntax = "proto3";

package dbp;
import "dbp.msg.proto";
message Nosub
{
    Msg msg = 1;
    string id = 2;
    uint32 error = 3;
}
```

`dbp.ready.proto`

```protobuf
syntax = "proto3";

package dbp;
import "dbp.msg.proto";
message Ready
{
    Msg msg = 1;
    string id = 2;
}
```

## 数据消息

### 消息：

* added （Core->LWS）与主题业务相关的具体对象的新增操作
  * name string 主题名称
  * id string `sub`消息中携带的标识符
  * object 主题业务相关的具体对象
* changed（Core->LWS）修改（作为预留的消息类型）
  * name string 主题名称
  * id string `sub`消息中携带的标识符
  * object 主题业务相关的具体对象
* removed（Core->LWS）删除（作为预留的消息类型）
  * name string 主题名称
  * id string `sub`消息中携带的标识符
  * object 主题业务相关的具体对象

### 过程解释：

当订阅操作完成，并且链上的相关数据改变时，Core便会将这些改变以数据消息的形式发送到LWS。LWS接收到数据消息的时候先确认消息的操作类型，再确认消息携带的topic类别并（通过本地与订阅操作绑定的回调函数）进行特定的处理。

站在LWS角度，每次接收到数据消息都表示链上数据已发生变化。由于是链上数据，数据本身只可能发生add不太可能发生change以及remove，所以我们主要围绕added消息类型进行设计，changed和removed作为预留的数据消息类型保留。

`dbp.added.proto`

```protobuf
syntax = "proto3";

package dbp;
import "google/protobuf/any.proto";
import "dbp.msg.proto";
message Added
{
    Msg msg = 1;
    string name = 2;
    string id = 3;
    google.protobuf.Any object = 4;
}
```

`dbp.changed.proto`

```protobuf
syntax = "proto3";

package dbp;
import "google/protobuf/any.proto";
import "dbp.msg.proto";
message Changed
{
    Msg msg = 1;
    string name = 2;
    string id = 3;
    google.protobuf.Any object = 4;
}
```

`dbp.removed.proto`

```protobuf
syntax = "proto3";

package dbp;
import "google/protobuf/any.proto";
import "dbp.msg.proto";
message Removed 
{
    Msg msg = 1;
    string name = 2;
    string id = 3;
    google.protobuf.Any object = 4;
}
```

### 主题与业务对象说明：



## 远程过程调用

### 消息：

* method（LWS->Core）
  * method string 调用的方法名称
  * params 方法的参数
  * id string 本次调用由LWS生成的标识符
* result（Core->LWS）
  * id string method消息中携带的标识符
  * error uint8 可选整型，用于标识错误类型，0：未找到对应的远程方法
  * result repeat object 调用返回值，类型为与调用相关的业务对象数组，长度大于等于0

### 过程解释：

远程过程调用作为协议的另一个重要组成部分，主要用于实现REQ-REP模型，同时也是LWS主动发起的与业务相关的请求的唯一方式（“订阅管理”非业务相关）。

LWS的交易数据上链，以及主动实现与链上数据的同步均可使用远程过程调用的方式标准化实现。method消息中的字段可以与http协议中的url相类比，如：

```url
/sendtransaction?data=0x00000001b&nonce=0x11&id=11010
```

，其中method对应于path。

调用执行前Core先检查是否存在对应的方法，如果存在则执行该方法并通过`result`消息返回结果到LWS。

如果不存在对应的方法或者方法内部出现异常则通过`result`消息返回错误信息到LWS。

`dbp.method.proto`

```protobuf
syntax = "proto3";

package dbp;
import "google/protobuf/any.proto";
import "dbp.msg.proto";
message Method 
{
    Msg msg = 1;
    string method = 2;
    string id = 3;
    google.protobuf.Any params = 4;
}
```

`dbp.result.proto`

```protobuf
syntax = "proto3";

package dbp;
import "google/protobuf/any.proto";
import "dbp.msg.proto";
message Result
{
    Msg msg = 1;
    string id = 2;
    uint32 error = 3;
    repeated google.protobuf.Any result = 4;
}
```

### 参数类型与返回值类型说明

暂略

## 修改记录

| 日期       | 版本 | 内容 | 修改人   |
| ---------- | ---- | ---- | -------- |
| 2018-08-09 | 0.1  | pre1 | Chun Gao |
| 2018-08-13 | 0.2  | pre2 | Chun Gao |

