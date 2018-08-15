### RPC文档

<> 标注的参数为必须传递的参数 <br>
[] 标注的参数为可省略的参数 optional


```bash
addnewtemplate <type> <params>
```
根据类型添加一个创建并添加一个新模板

```bash
addnode <node>
```
添加一个远程节点，可以用域名或IP表示

```bash
createtransaction <fromaddress> <toaddress>
 <amount> [txfee=0.0001] [fork=0] [data]
```
创建一个交易

```bash
decoderawtransaction <hex string>
```
解码原始交易

```bash
encryptkey <pubkey> <passphrase> [oldpassphrase]
```
加密一个公钥

```bash
exportkey <pubkey>
```
导出公钥

```bash
exporttemplate <templateaddress>
```
导出模板

```bash
getbalance [fork=0] [address]
```
获得余额

```bash
getblock <hash>
```
得到一个块的详情

```bash
getblockcount [fork=0]
```
得到指定分支上块的数量，默认为主链

```bash
getblockhash <index> [fork=0]
```
得到区块Hash

```bash
getforkcount
```
得到分支数量

```bash
getgenealogy [fork=0]
```
得到指定分支的家谱 默认为主链条

```bash
getlocation <blockhash>
```
根据区块Hash得到块的位置

```bash
getnewkey [passphrase]
```
待定

```bash
getpeercount
```
得到节点数量

```bash
getpubkeyaddress <pubkey>
```
得到钱包地址

````bash
gettemplateaddress <tid>
````
得到模板地址

```bash
gettransaction <txid> [serialized=0]
```
得到交易

```bash
gettxpool [fork=0] [detail=0]
```
（待定）

```bash
getwork [prev hash]
```
得到工作量证明的详情

```bash
help [command]
```
查看特定命令的说明

```bash
importkey <serialized key>
```
（待定）

```bash
importprivkey <privkey> [passphrase]
```
导入私钥匙

```bash
importtemplate <templatedata>
```
导入模板

```bash
listkey
```
（待定）

```bash
listpeer
```
列出P2P网络中节点情况

```bash
listtransaction [count=10] [from=0]
```
列出交易

```bash
lockkey <pubkey>
```
对指定公钥上锁

```bash
makekeypair
```
生成一对密钥对

```bash
maketemplate <type> <params>
```
创建一个新模板

```bash
removependingtx <txid>
```
移除正在等待的交易

```bash
removenode <node>
```
移除远程节点

```bash
resyncwallet [address]
```
根据指定钱包地址，同步钱包的交易

```bash
sendfrom <fromaddress> <toaddress> <amount> [
txfee=0.0001] [fork=0]
```
(待定)

```bash
sendtransaction <hex string> [checkinputs=1]
```
待定

```bash
signmessage <pubkey> <message>
```
待定

```bash
signtransaction <hex string>
```
签名交易

```bash
stop
```
停止当前节点的服务

```bash
submitwork <data> <spent address> <mintkey>
```
（待定）

```bash
unlockkey <pubkey> <passphrase> [timeout=0]
```
对指定公钥解锁，如果没有指定密码，就为空字符串

```bash
validateaddress <address>
```
校验地址

```bash
verifymessage <pubkey> <message> <signature>
```
（待定）