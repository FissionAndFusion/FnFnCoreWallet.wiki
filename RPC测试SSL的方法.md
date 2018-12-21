<br>一、安装证书：
<br>1）在~/.multiverse/目录下创建目录fncert
<br>mkdir fncert
<br>
<br>2）将证书及私钥拷贝到fncert目录下
<br>ca.crt
<br>server.crt
<br>server.key
<br>client.crt
<br>client.key
<br>
<br>
<br>二、测试方法：
<br>1）双向认证
<br>multiverse -rpcssl=1 -rpcsslverify=1 -rpccafile="~/.multiverse/fncert/ca.crt" -rpccertfile="~/.multiverse/fncert/server.crt" -rpcpkfile="~/.multiverse/fncert/server.key" -debug
<br>multiverse-cli -rpcssl=1 -rpcsslverify=1 -rpccafile="~/.multiverse/fncert/ca.crt" -rpccertfile="~/.multiverse/fncert/client.crt" -rpcpkfile="~/.multiverse/fncert/client.key" -debug
<br>
<br>2）双向都不认证
<br>multiverse -rpcssl=1 -rpccertfile="~/.multiverse/fncert/server.crt" -rpcpkfile="~/.multiverse/fncert/server.key" -debug
<br>multiverse-cli -rpcssl=1 -debug
<br>
<br>3）服务器认证客户端，客户端不认证服务器
<br>multiverse -rpcssl=1 -rpcsslverify=1 -rpccafile="~/.multiverse/fncert/ca.crt" -rpccertfile="~/.multiverse/fncert/server.crt" -rpcpkfile="~/.multiverse/fncert/server.key" -debug
<br>multiverse-cli -rpcssl=1 -rpccertfile="~/.multiverse/fncert/client.crt" -rpcpkfile="~/.multiverse/fncert/client.key" -debug
<br>
<br>4）服务器不认证客户端，客户端认证服务器
<br>multiverse -rpcssl=1 -rpccertfile="~/.multiverse/fncert/server.crt" -rpcpkfile="~/.multiverse/fncert/server.key" -debug
<br>multiverse-cli -rpcssl=1 -rpcsslverify=1 -rpccafile="~/.multiverse/fncert/ca.crt" -debug
<br>