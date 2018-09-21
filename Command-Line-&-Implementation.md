# 命令行及其实现细节

## 命令格式约定：
 - 可选标志：<必选参数>, (可选参数), (可选参数=默认值)
 - 类型标志：numeric，$double$, \*bool\*, "str", {object}, [array]
 - 每一个参数由可选标志+类型+名称表示
 - 以`multiverse cmd <required1> <*required2*> <{required3}> ("optional1") (["optional2"]) ([{optional3}])`为例
   + `multiverse cmd`是调用cmd命令
   + `<required0>` required1是int64类型的必选参数
   + `<$required1$>` required2是double类型的必选参数
   + `<*required2*>` required2是bool类型的必选参数
   + `<{required3}>` required3是object类型的必选参数
   + `("optional1")` optional1是字符串类型的可选参数
   + `(["optional2"])` optional2是字符串数组类型的可选参数
   + `([{optional3}])` optional3是object数组类型的可选参数
 - 以`multiverse cmd -r=<required1> -o=("optional1")`为例
   + `multiverse cmd`是调用cmd命令
   + `-r=<required1>` required1由-r指定
   + `-o=("optional1")` optional1由-o指定

## commands
 - [help](#help)
 - [stop](#stop)
 - [peer](#peer)
   + [getpeercount](#getpeercount)
   + [listpeer](#listpeer)
 - [fork](#fork)
   + [getforkcount](#getforkcount)
   + [getgenealogy](#getgenealogy)
 - [node](#node)
   + [addnode](#addnode)
   + [removenode](#removenode)
 - [block](#block)
   + [getlocation](#getlocation)
   + [getblockcount](#getblockcount)
   + [getblockhash](#getblockhash)
   + [getblock](#getblock)
 - [transaction](#transaction)
   + [gettxpool](#gettxpool)
   + [removependingtx](#removependingtx)
   + [gettransaction](#gettransaction)
   + [sendtransaction](#sendtransaction)
   + [listtransaction](#listtransaction)
   + [createtransaction](#createtransaction)
   + [signtransaction](#signtransaction)
   + [decodetransaction](#decodetransaction)
   + [sendfrom](#sendfrom)
   + [signmessage](#signmessage)
   + [verifymessage](#verifymessage)
 - [key](#key)
   + [listkey](#listkey)
   + [getnewkey](#getnewkey)
   + [encryptkey](#encryptkey)
   + [lockkey](#lockkey)
   + [unlockkey](#unlockkey)
   + [listaddress](#listaddress)
   + [importprivkey](#importprivkey)
   + [importkey](#importkey)
   + [exportkey](#exportkey)
   + [makekeypair](#makekeypair)
   + [getpubkeyaddress](#getpubkeyaddress)
   + [validateaddress](#validateaddress)
 - [template](#template)
   + [addnewtemplate](#addnewtemplate)
   + [importtemplate](#importtemplate)
   + [exporttemplate](#exporttemplate)
   + [maketemplate](#maketemplate)
   + [gettemplateaddress](#gettemplateaddress)
 - [wallet](#wallet)
   + [resyncwallet](#resyncwallet)
   + [getbalance](#getbalance)
 - [POW](#POW)
   + [getwork](#getwork)
   + [submitwork](#submitwork)

### help
```bash
   multiverse (COMMAND) help
```

### stop

1. 用法
```bash
   multiverse stop
```
2. 命令详解

   停止关闭节点服务，正常退出。
- 无子参数
- 推荐的退出方式，降低数据损坏概率

3. 命令基本实现

- 通过调用Service模块的Shutdown接口实现服务停止
```cpp
 pService->Shutdown();
```

- Shutdown方法通过调用extern声明的外部函数MvShutdown()来实现停止
```cpp
void MvShutdown()
{
    //mvEntry是CMvEntry类型，为整个程序运行的实例变量
    mvEntry.Stop();
}
```

### peer
#### getpeercount

1. 用法
```bash
   multiverse getpeercount
```
2. 命令详解

   得到P2P网络内互连的节点的数量
- 无子参数
- 返回值 >= 1

3. 命令基本实现

- 通过Service模块的GetPeerCount接口直接得到节点数量
```cpp
 int GetPeerCount();
```

- GetPeerCount通过构造CWalleveEventPeerNetGetCount事件类型，再通过NetWork模块的DispatchEvent方法分发出去，同步返回结果。
```cpp
int CService::GetPeerCount()
{
    CWalleveEventPeerNetGetCount eventGetPeerCount(0);
    if (pNetwork->DispatchEvent(&eventGetPeerCount))
    {
        return eventGetPeerCount.result;
    }
    return 0;
}
```

#### listpeer

1. 用法
```bash
   multiverse listpeer
```
2. 命令详解

   得到P2P网络内互连的节点列表信息
- 无子参数
- 结果返回json数组

3. 命令基本实现

- 通过Service模块的GetPeers接口得到节点列表,并把列表转为json数组形式返回
```cpp
vector<network::CMvPeerInfo> vPeerInfo;
    pService->GetPeers(vPeerInfo);
```

- GetPeers接口首先构造WalleveEventPeerNetGetPeers类型的事件，通过NetWork模块的DispatchEvent方法把事件分发出去，同步返回结果，也就是节点列表。
```cpp
void CService::GetPeers(vector<network::CMvPeerInfo>& vPeerInfo)
{
    vPeerInfo.clear();
    CWalleveEventPeerNetGetPeers eventGetPeers(0);
    if (pNetwork->DispatchEvent(&eventGetPeers))
    {
        vPeerInfo.reserve(eventGetPeers.result.size());
        for (unsigned int i = 0;i < eventGetPeers.result.size();i++)
        {
            vPeerInfo.push_back(static_cast<network::CMvPeerInfo&>(eventGetPeers.result[i]));
        }
    }
}
```


### fork
#### getforkcount

1. 用法
```bash
   multiverse getforkcount
```
2. 命令详解

   得到所有分支的数量
- 无子参数
- 如果只有一条主链条，那么该命令返回1，也就是说这个命令返回的值至少 >= 1,任何情况下必须有一条主链。

3. 命令基本实现

- 通过调用Service模块的GetForkCount接口来直接查询所有分支数量
```cpp
 int  GetForkCount();
```

- Service模块的GetForkCount直接通过mapForkStatus.size()方法得到分支的数量，也就是std::map中key的数量
```cpp
int  CService::GetForkCount()
{
    return mapForkStatus.size();
}
```
#### getgenealogy
```bash
   multiverse getgenealogy ("forkHash=\"\"")
```

### node
#### addnode

1. 用法
```bash
   multiverse addnode [node_ip or node_domain]
   multiverse addnode <"host">
   1. host    ip, ip:port, domain, domain:port
```
2. 命令详解

   添加节点
- 子参数不能省略
- 子参数可以是节点的IP地址，也可以是节点的域名地址

3. 命令基本实现

- 通过Service模块的AddNode接口添加节点.
```cpp
 bool AddNode(const walleve::CNetHost& node);
```

- 通过NetWork模块DispatchEvent方法分发CWalleveEventPeerNetAddNode类型的事件，添加结果同步返回
```cpp
bool CService::AddNode(const CNetHost& node)
{
    CWalleveEventPeerNetAddNode eventAddNode(0);
    eventAddNode.data = node;
    return pNetwork->DispatchEvent(&eventAddNode);
}
```

#### removenode

1. 用法
```bash
   multiverse removenode [node_ip or node_domain]
   multiverse removenode <"host">
   1. host    ip, ip:port, domain, domain:port
```
2. 命令详解

   删除节点
- 子参数不能省略
- 子参数可以是节点的IP地址，也可以是节点的域名地址

3. 命令基本实现

- 通过Service模块的RemoveNode接口删除节点。
```cpp
bool RemoveNode(const walleve::CNetHost& node);
```

- 通过NetWork模块DispatchEvent方法分发CWalleveEventPeerNetRemoveNode类型的事件，删除结果同步返回
```cpp
bool CService::RemoveNode(const CNetHost& node)
{
    CWalleveEventPeerNetRemoveNode eventRemoveNode(0);
    eventRemoveNode.data = node;
    return pNetwork->DispatchEvent(&eventRemoveNode);
}
```

### block

#### getlocation

1. 用法
```bash
   multiverse getlocation [block hash]
   multiverse getlocation <"block_hash">
```
2. 命令详解

   得到特定区块的位置，返回区块所在的分支(uint256型的fork hash)和高度
- 子参数不能省略
- 子参数block hash是区块Hash的十六进制字符串(Hex String)

3. 命令基本实现

- 通过Service模块的GetBlockLocation接口直接得到区块位置
```cpp
bool GetBlockLocation(const uint256& hashBlock,uint256& hashFork,int& nHeight);
```

- GetBlockLocation接口通过WorldLine模块的GetBlockLocation接口来得到区块位置
```cpp
bool CService::GetBlockLocation(const uint256& hashBlock,uint256& hashFork,int& nHeight)
{
    return pWorldLine->GetBlockLocation(hashBlock,hashFork,nHeight);
}
```

- WorldLine模块通过调用CBlockBase类的RetrieveIndex方法来通过数据库查询到特定的区块索引，然后根据索引得到区块所在分支的fork hash和高度。
```cpp
bool CWorldLine::GetBlockLocation(const uint256& hashBlock,uint256& hashFork,int& nHeight)
{
    // 通过区块的hash来查找区块的索引
    CBlockIndex* pIndex = NULL;
    if (!cntrBlock.RetrieveIndex(hashBlock,&pIndex))
    {
        return false;
    }
    //索引可以直接得到区块的fork hash和区块高度
    hashFork = pIndex->GetOriginHash();
    nHeight = pIndex->GetBlockHeight();
    return true;
}
```

#### getblockcount

1. 用法
```bash
   multiverse getblockcount [fork=0]
   multiverse getblockcount ("forkHash=\"\"")
```
2. 命令详解

   根据特定分支Hash来查询分支的区块数量
- 后面跟着的fork参数是Fork Hash的十六进制字符串（Hex String）表示
- 默认的分支是主链，主链是特殊的分支 fork hash为0

3. 命令基本实现

- 首先通过fork hash的Hex String得到fork hash的uint256的形式。
```cpp
 const uint256 GetForkHash(const json_spirit::Array& params,int index)
{
    uint256 fork;
    if (params.size() > index) 
    { 
        fork.SetHex(params[index].get_str());
    }
    /*
     如果fork hash为0,那么表示的就是创世区块的Hash，
     也就是主链的fork hash
    */
    if (fork == 0) 
    {
        fork = pCoreProtocol->GetGenesisBlockHash();
    }
    return fork;
}
```

- 通过Service模块的接口GetBlcokCount来根据fork hash查出特定分支的区块数量
```cpp
int  GetBlockCount(const uint256& hashFork);
```

- Service模块的GetBlockCount通过mapForkStatus这个map数据结构来查出特定分支的状态，从而得到区块数量
```cpp
int CService::GetBlockCount(const uint256& hashFork)
{
    //加读锁，暂时不用care
    boost::shared_lock<boost::shared_mutex> rlock(rwForkStatus);

    // mapForkStatus 建立 （forkhash => ForkStatus）的映射关系，可以通过Hash查询到特定fork的状态

    //mapForkStatus是Service模块初始调用的时候通过WorldLine模块的GetForkStatus接口得到的
    map<uint256,CForkStatus>::iterator it = mapForkStatus.find(hashFork);
    if (it != mapForkStatus.end())
    {
        //分支区块数量 = 分支最后一个区块高度 + 1,因为高度是从0开始的
        return ((*it).second.nLastBlockHeight + 1);
    }
    return 0;
}
```
#### getblockhash

1. 用法
```bash
   multiverse getblockhash [index] [fork hash=0]
   multiverse getblockhash <index> ("forkHash=\"\"")
```
2. 命令详解

   根据区块索引和fork hash得到特定分支上的区块hash（Hex String）
- 子参数index不能省略，子参数 fork hash可以省略，如果省略就默认为0,特定为主链。如果不省略，那么就传入指定的fork hash为Hex String形式
- 子参数index表示索引，可以理解成区块高度

3. 命令基本实现

- 把传入的index转换为区块高度用int表示，把传入的fork hash的Hex String转换为uint256类型的fork hash。然后通过转换之后的fork hash和区块高度调用Service模块的GetBlockHash接口来查询区块hash。
```cpp
    int nHeight = params[0].get_int();
    uint256 fork = GetForkHash(params,1);
    uint256 hash = 0;
    if (!pService->GetBlockHash(fork,nHeight,hash))
    {
        throw JSONRPCError(RPC_INVALID_PARAMETER, "Block number out of range.");
    }
    return (hash.GetHex());
```

- 详解在以下注释中
```cpp
bool CService::GetBlockHash(const uint256& hashFork,int nHeight,uint256& hashBlock)
{
    //如果传入的高度索引为负数，那么就返回指定分支上最后一个区块的hash
    if (nHeight < 0)
    {
        boost::shared_lock<boost::shared_mutex> rlock(rwForkStatus);
        map<uint256,CForkStatus>::iterator it = mapForkStatus.find(hashFork);
        if (it == mapForkStatus.end())
        {
            return false;
        }
        hashBlock = (*it).second.hashLastBlock;
        return true;
    }
    //如果传入的高度索引大于等于0,那么就通过WorldLine模块的GetBlockHash接口得到指定分支上的区块hash
    return pWorldLine->GetBlockHash(hashFork,nHeight,hashBlock);
}
```

- WorldLine模块中的GetBlockHash，详解在注释中。
```cpp
bool CWorldLine::GetBlockHash(const uint256& hashFork,int nHeight,uint256& hashBlock)
{
    CBlockIndex* pIndex = NULL;
    //通过BlockBase的RetrieveFork接口查询到指定分支最后一个区块的索引Index，与指定高度对比，一旦高度超出最后一个区块的高度，那么越界
    if (!cntrBlock.RetrieveFork(hashFork,&pIndex) || pIndex->GetBlockHeight() < nHeight)
    {
        return false;
    }
    //然后通过Index得到的区块高度与指定高度对比，逐步向前区块查询，找到通过索引的GetBlockHash方法得到区块Hash
    while (pIndex != NULL && pIndex->GetBlockHeight() > nHeight)
    {
        pIndex = pIndex->pPrev;
    }
    hashBlock = !pIndex ? 0 : pIndex->GetBlockHash();
    return (pIndex != NULL);
}
```

#### getblock

1. 用法
```bash
   multiverse getblock [block hash]
   multiverse getblock <"block_hash">
```
2. 命令详解

   根据block hash得到特定区块的详情。
- 子参数不能省略
- 子参数block hash是区块Hash的十六进制字符串(Hex String)
- 返回详情以block的json对象返回

3. 命令基本实现

- 通过Service模块的GetBlock接口直接查询
```cpp
bool GetBlock(const uint256& hashBlock,CBlock& block,uint256& hashFork,int& nHeight);
```

- 通过WorldLine模块的GetBlock接口和GetBlockLocation接口分别查出相应的区块的信息 
```cpp
bool CService::GetBlock(const uint256& hashBlock,CBlock& block,uint256& hashFork,int& nHeight)
{
    return pWorldLine->GetBlock(hashBlock,block) 
           && pWorldLine->GetBlockLocation(hashBlock,hashFork,nHeight);
}
```

### transaction
#### gettxpool
```bash
   multiverse gettxpool ("forkHash=\"\"") (*detail=false*)
```
#### removependingtx
```bash
   multiverse removependingtx <"txid">
```
#### gettransaction
```bash
   multiverse gettransaction <"txid">
```
#### sendtransaction
```bash
   multiverse sendtransaction <"txdata">
```
#### listtransaction
```bash
   multiverse listtransaction (count=10) (offset=0)
```
#### createtransaction
```bash
   multiverse createtransaction <"from"> <"to"> <amount> (txfee) ("forkHash") ("vchdata")
```
#### signtransaction
```bash
   multiverse signtransaction <"txdata">
```
#### decodetransaction
```bash
   multiverse decodetransaction <"txdata">
```
#### sendfrom
```bash
   multiverse sendfrom <"from"> <"to"> <amount> (txfee) ("forkHash")
```
#### signmessage
```bash
   multiverse signmessage <"pubKey"> <"message">
```
#### verifymessage
```bash
   multiverse verifymessage <"pubKey"> <"message"> <"sign">
```

### key
#### listkey
```bash
   multiverse listkey
```
#### getnewkey
```bash
   multiverse getnewkey ("passphrase")
```
#### encryptkey
```bash
   multiverse encryptkey <"pubKey"> <"passphrase"> ("old_passphrase")
```
#### lockkey
1. 用法
```bash
   multiverse lockkey <"pubKey" or "address">
```
2. 命令详解

锁定指定的key，参数可以是key，也可以是pubkey类型的地址，如果是template类型的有效地址，命令将通知用户本命令只针对pubkey有效。

#### unlockkey
1. 用法
```bash
   multiverse unlockkey <"pubKey" or "address"> <"passphrase"> (timeout)
```
2. 命令详解

解锁指定的key，参数可以是key，也可以是pubkey类型的地址，密文是必须输入的参数，超时值是optional的，若不输入则永久解锁，timeout其单位以秒计，表示解锁时间，一旦这个倒计时归0，此key将自动重新锁定，确保其安全。如果是template类型的有效地址，命令将通知用户本命令只针对pubkey有效。

#### listaddress
1. 用法
```bash
   multiverse listaddress
```
2. 命令详解

列出钱包中以下两类的所有地址：
* 公钥地址
* 模板地址

#### importprivkey
```bash
   multiverse importprivkey <"privKey"> ("passphrase")
```
#### importkey
```bash
   multiverse importkey <"vchKey">
```
#### exportkey
```bash
   multiverse exportkey <"pubKey">
```
#### makekeypair
1. 用法
```bash
   multiverse makekeypair
```
2. 命令详解

   生成一对公钥私钥
- 使用椭圆曲线Ed25519算法生成密钥对
- 返回详情以密钥对的json对象返回

3. 命令基本实现

- 调用以下函数生成密钥对
```cpp
uint256 CryptoMakeNewKey(CCryptoKey& key)
{
    uint256 pk;
    //libsodium的库函数
    crypto_sign_ed25519_keypair((uint8*)&pk,(uint8*)&key);
    return pk;
}
```

#### getpubkeyaddress

1. 用法
```bash
   multiverse getpubkeyaddress [pubkey]
   multiverse getpubkeyaddress <"pubKey">
```
2. 命令详解

   通过对公钥进行计算，得到钱包地址
- 子参数pubkey不能省略
- 返回钱包地址

3. 命令基本实现

- 把传入的pubkey构造成CDestination类型，表示一个目地地址
```cpp
    crypto::CPubKey pubkey;
    pubkey.SetHex(params[0].get_str());
    CDestination dest(pubkey);
```
```cpp
 void SetPubKey(const multiverse::crypto::CPubKey& pubkey)
{
    //目的地址会加入一个特定的pubkey前缀
    prefix = PREFIX_PUBKEY;
    //真正的pubkey被存储到data字段中
    data = pubkey;
}
```
- 再通过得到的dest目的地址构造一个CMvAddress类型表示地址,CMvAddress类继承自CDestination。调用CMvAddress的toString方法得到字符串形式的地址
```cpp
CMvAddress(dest).ToString();
```

```cpp
string CMvAddress::ToString() const
{
    string strDataBase32;
    //通过base32算法转换pubkey为base32字符串
    crypto::Base32Encode(data.begin(),strDataBase32);
    //通过前缀组合Base32字符串，最终得到钱包地址的字符串形式（BTC的钱包地址是用Base58生成，这里稍微有不一样的地方）
    return (string(1,'0' + prefix) + strDataBase32);
}
```

#### validateaddress
```bash
   multiverse validateaddress <"address">
```

### template
#### addnewtemplate

1. 用法
```bash
   multiverse addnewtemplate [type] [params]
   multiverse addnewtemplate <"type"> <{params}>
   2. params
      {
         "required"    (int, required)
         "pubkeys":
         {
             "pubKey":"weight"
         }
      }
```
2. 命令详解

   添加新的模板
- 子参数type和params不能省略
- params一般是以json对象的形式传入
- 返回模板地址

- type参数有weighted，multisig，fork，mint，delegate
- params参数有以下类型:

weighted(带权重多重签名模板):

{ "required":"\<int type\>", "pubkeys":["\<hex string type\>",...]}

multisig(简单多重签名模板):

{ "required":"\<int type\>", "pubkeys":["\<hex string type\>",...]}

fork(创建子分支模板):

{ "redeem":"\<hex string type\>", "fork":"\<fork hash hex string type\>"}

mint:

{"mint": "\<pubkey hex string type\>", "spent": "\<wallet address\>"}

delegate:

{"delegate": "\<pubkey hex string type\>", "owner": "\<address\>"}


3. 命令基本实现

- 通过调用RPCMode中的MakeTemplate根据相应的type和params构造一个新模板,并返回模板指针，失败返回NULL
```cpp
CTemplatePtr CRPCMod::MakeTemplate(const string& strType,const Object& obj);
```

- MakeTemplate方法通过判断不同的模板类型，调用相应模板类的构造函数构造模板实例
```cpp
CTemplatePtr CRPCMod::MakeTemplate(const string& strType,const Object& obj)
{
    CTemplatePtr ptr;
    if (strType == "weighted")
    {
        const Value& req = find_value(obj,"required");
        if (req.type() != int_type)
        {
            throw JSONRPCError(RPC_INVALID_PARAMETER, "Invalid parameter, missing required");
        }
        int nRequired = req.get_int();
        const Value& pubkeys = find_value(obj,"pubkeys");
        const Object& o = pubkeys.get_obj();
        vector<pair<crypto::CPubKey,unsigned char> > vPubKey;
        BOOST_FOREACH(const Pair& s,o)
        {
            crypto::CPubKey pubkey = GetPubKey(s.name_);
            int nWeight = s.value_.get_int();
            if (nWeight <= 0 || nWeight >= 256)
            {
                throw JSONRPCError(RPC_INVALID_PARAMETER, "Invalid parameter, missing weight");
            }
            vPubKey.push_back(make_pair(pubkey,(unsigned char)nWeight));
        }
        ptr = CTemplatePtr(new CTemplateWeighted(vPubKey,nRequired));
    }
    else if (strType == "multisig")
    {
        const Value& req = find_value(obj,"required");
        if (req.type() != int_type)
        {
            throw JSONRPCError(RPC_INVALID_PARAMETER, "Invalid parameter, missing required");
        }
        int nRequired = req.get_int();
        const Value& pubkeys = find_value(obj,"pubkeys");
        const Array& ks = pubkeys.get_array();
        vector<crypto::CPubKey> vPubKey;
        for (int i = 0;i < ks.size();i++)
        {
            vPubKey.push_back(GetPubKey(ks[i]));
        } 
        ptr = CTemplatePtr(new CTemplateMultiSig(vPubKey,nRequired));
    }
    else if (strType == "fork")
    {
        const Value& redeem = find_value(obj,"redeem");
        const Value& fork = find_value(obj,"fork");
        CMvAddress address(redeem.get_str());
        if (address.IsNull())
        {
            throw JSONRPCError(RPC_INVALID_PARAMETER, "Invalid parameter, missing redeem address");
        }
        uint256 hashFork(fork.get_str());
        ptr = CTemplatePtr(new CTemplateFork(static_cast<CDestination&>(address),hashFork));
    }
    else if (strType == "mint")
    {
        const Value& mint = find_value(obj,"mint");
        const Value& spent = find_value(obj,"spent");
        crypto::CPubKey keyMint = GetPubKey(mint);
        CMvAddress addrSpent(spent.get_str());
        if (addrSpent.IsNull())
        {
            throw JSONRPCError(RPC_INVALID_PARAMETER, "Invalid parameter, missing spent address");
        }
        ptr = CTemplatePtr(new CTemplateMint(keyMint,static_cast<CDestination&>(addrSpent)));
    }
    else if (strType == "delegate")
    {
        const Value& delegate = find_value(obj,"delegate");
        const Value& owner = find_value(obj,"owner");
        crypto::CPubKey keyDelegate = GetPubKey(delegate);
        CMvAddress addrOwner(owner.get_str());
        if (addrOwner.IsNull())
        {
            throw JSONRPCError(RPC_INVALID_PARAMETER, "Invalid parameter, missing owner address");
        }
        ptr = CTemplatePtr(new CTemplateDelegate(keyDelegate,static_cast<CDestination&>(addrOwner)));
    }
    return ptr;
}
```

- 分别详解不同模板类。

 1. CTemplateMint类：
```cpp
//CTemplateMint继承CTemplateGeneric类
CTemplateMint::CTemplateMint(const CPubKey& keyMintIn,const CDestination& destSpendIn)
: CTemplateGeneric(TEMPLATE_MINT),keyMint(keyMintIn),destSpend(destSpendIn)
{
    // 检查目标地址是否是公钥，如果是就构建模板。如果不是，检查目标地址是否是可消费的，如果是，同样继续构造模板
    if (destSpend.IsPubKey() || IsTxSpendableType(destSpend))
    {
        //存在于CTemplateGeneric类中
        BuildTemplate();
    }
}
```

```cpp
 void CTemplateGeneric::BuildTemplate()
{
    //构建模板数据，把模板数据写入vchData中
    BuildTemplateData();
    //再通过vchData和模板类型构造模板ID
    nTemplateId = CTemplateId(nTemplateType,multiverse::crypto::CryptoHash(&vchData[0],vchData.size()));
}
```

```cpp
void CTemplateMint::BuildTemplateData()
{
    //模板数据其实就是按顺序把mint pubkey字段，消费目标地址字段前缀和数据段写入vchData中
    vchData.clear();
    CWalleveODataStream os(vchData);
    os << keyMint << destSpend.prefix << destSpend.data;
}
```

2. CTemplateFork类

```cpp
CTemplateFork::CTemplateFork(const CDestination& destRedeemIn,const uint256& hashForkIn)
: CTemplateGeneric(TEMPLATE_FORK),destRedeem(destRedeemIn),hashFork(hashForkIn)
{
    //参考mint模板类的解释
    if (destRedeem.IsPubKey() || IsTxSpendableType(destRedeem))
    {
        //同上
        BuildTemplate();
    }
}
```

```cpp
void CTemplateFork::BuildTemplateData()
{
    //同样也是把创建模板所需要的所有输入字段写入vchData中
    vchData.clear();
    CWalleveODataStream os(vchData);
    os << destRedeem.prefix << destRedeem.data << hashFork;
}

```

3. CTemplateDelegate类
```cpp
CTemplateDelegate::CTemplateDelegate(const CPubKey& keyDelegateIn,const CDestination& destOwnerIn)
: CTemplateGeneric(TEMPLATE_DELEGATE),keyDelegate(keyDelegateIn),destOwner(destOwnerIn)
{
    //同上
    if (destOwner.IsPubKey() || IsTxSpendableType(destOwner))
    {
        BuildTemplate();
    }
}
```

```cpp
void CTemplateDelegate::BuildTemplateData()
{
    //同上
    vchData.clear();
    CWalleveODataStream os(vchData);
    os << keyDelegate << destOwner.prefix << destOwner.data;
}
```

4. CTemplateWeighted类
```cpp
 CTemplateWeighted::CTemplateWeighted(const vector<pair<CPubKey,unsigned char> >& vPubKeyIn,int nRequiredIn)
: CTemplateGeneric(TEMPLATE_WEIGHTED),nRequired(nRequiredIn)
{
    //取出每个pubkey关联的权重进行累计
    int nWeightTotal = 0;
    for (int i = 0;i < vPubKeyIn.size();i++)
    {
        nWeightTotal += (int)vPubKeyIn[i].second;
        mapPubKeyWeight.insert(vPubKeyIn[i]);
    }

    //公钥数量必须<= 16 required必须再(0,256)之间。总权重必须>= required。required相当于总权限的一个最低值
    if (nRequired > 0 && nRequired < 256 && nWeightTotal >= nRequired && mapPubKeyWeight.size() == vPubKeyIn.size() && vPubKeyIn.size() <= 16)
    {
        BuildTemplate();
    }
}
```

```cpp
void CTemplateWeighted::BuildTemplateData()
{
    //几乎把所有的信息写入vchData
    vchData.clear();
    CWalleveODataStream os(vchData);
    os << (unsigned char)nRequired << (unsigned char)mapPubKeyWeight.size();
    for (map<CPubKey,unsigned char>::iterator it = mapPubKeyWeight.begin();it != mapPubKeyWeight.end();++it)
    {
        os << (*it).first << (*it).second;
    }
}
```

5. CTemplateMultiSig类
```cpp
CTemplateMultiSig::CTemplateMultiSig(const vector<CPubKey>& vPubKeyIn,int nRequiredIn)
: CTemplateWeighted(TEMPLATE_MULTISIG,nRequiredIn)
{
    //多重签名模板的所有传入公钥的权重都默认为1
    for (int i = 0;i < vPubKeyIn.size();i++)
    {
        mapPubKeyWeight.insert(make_pair(vPubKeyIn[i],1));
    }
    //传入的公钥数量就等于总权重
    int nWeightTotal = vPubKeyIn.size();
    //传入的公钥数量必须<= 16 Required也相当于公钥数量的最低值，这个最低值必须>0
    if (nRequired > 0 && vPubKeyIn.size() >= nRequired && mapPubKeyWeight.size() == vPubKeyIn.size() && vPubKeyIn.size() <= 16)
    {
        BuildTemplate();
    }
}
```

```cpp
void CTemplateMultiSig::BuildTemplateData()
{
    //几乎把所有的信息写入vchData
    vchData.clear();
    CWalleveODataStream os(vchData);
    os << (unsigned char)nRequired << (unsigned char)mapPubKeyWeight.size();
    for (map<CPubKey,unsigned char>::iterator it = mapPubKeyWeight.begin();it != mapPubKeyWeight.end();++it)
    {
        os << (*it).first;
    }
}
```

#### importtemplate
```bash
   multiverse importtemplate <"vchTemplate">
```
#### exporttemplate
```bash
   multiverse importtemplate <"address">
```
#### maketemplate
```bash
   multiverse maketemplate <"type"> <{params}>
   2. params
      {
         "required"    (int, required)
         "pubKeys":
         {
             "pubkey":"weight"
         }
      }
```
#### gettemplateaddress 
```bash
   multiverse gettemplateaddress <"templateID">
```

### wallet
#### resyncwallet
```bash
   multiverse resyncwallet
```
#### getbalance
```bash
   multiverse getbalance ("forkHash") ("address")
```

### POW
#### getwork
```bash
   multiverse getwork
```
#### submitwork
```bash
   multiverse submitwork <"workData"> <"address"> <"privKey">
```




| 整理者   | 日期       |
| -------- | ---------- |
| Shaohan Chen | to be continued |




