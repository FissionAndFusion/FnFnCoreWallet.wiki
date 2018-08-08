## 交易

### 概述
| 源文件             | 类                 |
| ------------------ | ------------------ |
| transaction.h destination.h | CTransaction CTxOutPoint CTxIn CDestination CTxOutput  |

### 交易的数据结构
---
FnFn链采用与比特币一致的 UTXO 模型记录交易，弱化了账户的概念。CTransaction类表示一笔交易，类成员有如下字段：
```cpp
 uint16 nVersion;
    uint16 nType;
    uint32 nLockUntil;
    uint256 hashAnchor;
    std::vector<CTxIn> vInput;
    CDestination sendTo;
    int64 nAmount;
    int64 nTxFee;
    std::vector<uint8> vchData;
    std::vector<uint8> vchSig;
```



| 整理者   | 日期       |
| -------- | ---------- |
| Shaohan Chen | to be continue |