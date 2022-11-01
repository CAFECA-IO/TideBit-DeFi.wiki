# TideBit Raw Transaction
### 基本規範: 
- 同一個時間內，同樣的交易只會有一筆
- 簽名方法: eip-712
- 資料排序
  - transactionType 優先於 txHash
  - currency 跟 amount 再跟 fee 後面跟 address
  - timestamp 在 signature 之前
  - signature 在最後
- [rlp encode function](https://github.com/CAFECA-IO/KnowledgeManagement/blob/ea3eb479380238b9632ef2335c58c5c88f25ae88/EthereumTransaction.md)

### 簽名資料格式
- eip-712 domain
```
const domain = [
    { name: "name", type: "string" },
    { name: "version", type: "string" },
    { name: "chainId", type: "uint256" },
    { name: "verifyingContract", type: "address" },
    { name: "salt", type: "bytes32" },
];
const domainData = {
    name: "TideBit Ex",
    version: "0.8.15",
    chainId: parseInt(web3.version.network, 10),
    verifyingContract: "0x",
    salt: "0x"
};
```
通過調用 eth_signTypedData_v3 來進行簽名：
```
web3.currentProvider.sendAsync(
{
    method: "eth_signTypedData_v3",
    params: [signer, data],
    from: signer
},
function(err, result) {
    if (err) {
        return console.error(err);
    }
    const signature = result.result.substring(2);
    const r = "0x" + signature.substring(0, 64);
    const s = "0x" + signature.substring(64, 128);
    const v = parseInt(signature.substring(128, 130), 16);
    // The signature is now comprised of r, s, and v.
    }
);
```
### 資料長度
| signarture | txHash(transaction hash) | address   |receivedAddress| currency     | sourceCurrency |targetCurrency| amount     | sourceAmount | targetAmount| availableBalance| lockedBalance |fee             |transactionType | timestamp |
| :----------|:-------------------------|:----------|:--------------|:-------------|:---------------|:-------------| :----------|:-------------|:------------|:----------------|:--------------|:---------------|:---------------|:----------|
| 66 Bytes   |   32 Bytes               | 20 Bytes  | 20 Bytes      | 20 Bytes     |20 Bytes        |20 Bytes      | 32 Bytes   | 32 Bytes     | 32 Bytes    |  32 Bytes       | 32 Bytes      | 16 Bytes       | 2 Bytes        | 8 Bytes   |
| 1. signarture = `${r}${s}${v}00` 2. `r` = 32 bytes of signature 3. `s` = 32 bytes of signature 4. `v` = 1 byte of signature 5. 補1個byte [0x00]    |使用 keccak256 演算法 |使用 [BIP-44 coin type 的編碼](https://github.com/satoshilabs/slips/blob/master/slip-0044.md)|使用 [BIP-44 coin type 的編碼](https://github.com/satoshilabs/slips/blob/master/slip-0044.md)|erc20 Token 可以放入地址|erc20 Token 可以放入地址|erc20 Token 可以放入地址|||||||1.deposit: 0x0001 2.withdraw: 0x0002 3.market: 0x0003 4.limit: 0x0004 5.cancel: 0x0005｜


## 入金
#### Request Parameters
| Parameter        |  Length                |  Code    | Required | Description |
| ---------        | ---------------------- | -------- | -------- | ----------- |
| transactionType  | 2 Bytes  (128+2 =130)  |  0x82    | Yes      | 交易類型: deposit |
| txHash           | 32 Bytes (128+32=160)  |  0xa0    | Yes      | 收款證明 transaction hash （from other exchange) |
| currency         | 20 Bytes (128+20=148)  |  0x94    | Yes      | 收款幣種 |
| amount           | 32 Bytes (128+32=160)  |  0xa0    | Yes      | 收款金額 |
| fee              | 16 Bytes (128+16=144)  |  0x90    | Yes      | 手續費 |
| address          | 20 Bytes (128+20=148)  |  0x94    | Yes      | 入金用戶地址 |
| signarture       | 66 Bytes (128+66=249)  |  0xf9    | Yes      | 簽署人: Tidebit operator(行員） |

| Parameter        |  Length                |  Code    | 
| ---------        | ---------------------- | -------- | 
| Total data Length| 188 Bytes              |  0xbc    |

#### JSON data
```
let json = {
  "transactionType": "deposit"，
  "txHash": "0x7a2271b60c5376dd715c8fda4545d545b876257b141ab57361cd03a762252510",
  "currency": "ETH",
  "amount": "1",
  "fee": "0",
  "address": "0x",
  "signarture": "0x",
}
```
#### RLP encoded data 
- RLP data 順序: [transactionType, txHash, currency, amount, fee, address, signarture]  
```
  f8            bc          82                0001             a0                1234567.......F  94               1234567.......F  a0              1234567.......F   90               1234567.......F   94              1234567......F  f9
|-------------|-----------|-----------------|----------------|-----------------|----------------|----------------|----------------|---------------|-----------------|----------------|-----------------|---------------|---------------|---------------|---------------|
  0xf7 +        length of   128 +length of    transactionType  128 +length of    txHash           128 +length of   currency         128 +length of  amount            128 +length of   fee               128 +length of   address        183 +length of  signarture
  1 Bytes       total data  transactionType   is deposit       txHash                             currency                          amount                            fee                                address                         signarture
  represent                 (2 Bytes)                          (32 Bytes)                         (20 Bytes)                        (32 Bytes)                        (16 Bytes)                         (20 Bytes)                      (66 Bytes)
  length of
  total data      
```
#### 簽名資料
```
const deposit = [
     {"name": "transactionType", "type": "string"},  // ++ to be checked
     {"name": "txHash", "type": "bytes32"},
     {"name": "currency", "type": "address"}
     {"name": "amount", "type": "uint256"}
     {"name": "fee", "type": "uint256"}
     {"name": "address", "type": "address"}
];
const message = {
    transactionType: "deposit", // 0x0001
    txHash: "0x7a2271b60c5376dd715c8fda4545d545b876257b141ab57361cd03a762252510",
    currency: "ETH",
    amount: "1",
    fee: "0",
    address: "0x",
};
const data = JSON.stringify({
    types: {
        EIP712Domain: domain,
        Deposit: deposit,
    },
    domain: domainData,
    primaryType: "Deposit",
    message: message
});
```
## 出金
#### Request Parameters
| Parameter        |  Length                |  Code    | Required | Description |
| ---------        | ---------------------- | -------- | -------- | ----------- |
| transactionType  | 2 Bytes  (128+2 =130)  |  0x82    | Yes      | 交易類型: withdraw |
| currency         | 20 Bytes (128+20=148)  |  0x94    | Yes      | 出金幣種 |
| amount           | 32 Bytes (128+32=160)  |  0xa0    | Yes      | 出金金額 |
| fee              | 16 Bytes (128+16=144)  |  0x90    | Yes      | 手續費 |
| receivedAddress  | 20 Bytes (128+20=148)  |  0x94    | Yes      | 收款人地址 (不一定同交易簽署人） |
| timestamp        | 8  Bytes (128+8 =148)  |  0x88    | Yes      | 委託時間 |
| signarture       | 66 Bytes (128+66=249)  |  0xf9    | Yes      | 簽署人: 簽署人: User |

| Parameter        |  Length                |  Code    | 
| ---------        | ---------------------- | -------- | 
| Total data Length| 164 Bytes              |  0xa4    |

#### JSON data
```
let json = {
  "transactionType": "withdraw"
  "currency": "ETH",
  "amount": "1",
  "fee": "0",
  "receivedAddress": "0x",
  "timestamp": "1664954245127",
  "signarture": "",
}
```
#### RLP encoded data 
- RLP data 順序: [transactionType, currency, amount, fee, receivedAddress, timestamp, signarture]

```
  f8            a4          82                0001             94                1234567.......F  a0              1234567.......F   90               1234567.......F   94              1234567......F   88                              f9
|-------------|-----------|-----------------|----------------|-----------------|-----------------|---------------|-----------------|----------------|-----------------|---------------|---------------|---------------|---------------|---------------|---------------|
  0xf7 +        length of   128 +length of    transactionType  128 +length of    currency         128 +length of  amount            128 +length of    fee               128 +length of  receivedAddress 128 +length of  timestamp       183 +length of  signarture
  1 Bytes       total data  transactionType   is deposit       currency                           amount                            fee                                 receivedAddress                  timestamp                      signarture
  represent                 (2 Bytes)                          (20 Bytes)                         (32 Bytes)                        (16 Bytes)                          (20 Bytes)                       (8 Bytes)                      (66 Bytes)
  length of
  total data
```
#### 簽名資料
```
const withdraw = [
     {"name": "transactionType", "type": "string"},  // ++ to be checked
     {"name": "currency", "type": "address"}
     {"name": "amount", "type": "uint256"}
     {"name": "fee", "type": "uint256"}
     {"name": "receivedAddress", "type": "address"}
     {"name": "timestamp", "type": "uint256"},
];
const message = {
    transactionType: "withdraw", // 0x0002
    currency: "ETH",
    amount: "1",
    fee: "0",
    receivedAddress: "0x",
    timestamp: "1664954245127"
};
const data = JSON.stringify({
    types: {
        EIP712Domain: domain,
        Withdraw: withdraw,
    },
    domain: domainData,
    primaryType: "Withdraw",
    message: message
});
```
## 出金收據
#### Request Parameters
| Parameter        |  Length                |  Code    | Required | Description |
| ---------        | ---------------------- | -------- | -------- | ----------- |
| txHash           | 32 Bytes (128+32=160)  |  0xa0    | Yes      | 出金證明 transaction hash （unique key) |
| currency         | 20 Bytes (128+20=148)  |  0x94    | Yes      | 出金帳號幣種 |
| availableBalance | 32 Bytes (128+32=160)  |  0xa0    | Yes      | 出金帳號該幣種餘額 |
| signarture       | 66 Bytes (128+66=249)  |  0xf9    | Yes      | 簽署人: Tidebit operator(行員） |

| Parameter        |  Length                |  Code    | 
| ---------        | ---------------------- | -------- | 
| Total data Length| 150 Bytes              |  0x96    |

#### JSON data
```
let json = {
  "signarture": "",
  "txHash": "0x715c8fda4545d545b87627a2271b60c5376dd57b141ab57361cd03a762252510",
  "currency": "ETH",
  "availableBalance": "99",
}
```
#### RLP encoded data 
- RLP data 順序: [txHash, currency, availableBalance, signarture]
```
  f8            96          a0                1234567.......F  94               1234567.......F  a0                1234567.......F   f9
|-------------|-----------|-----------------|----------------|----------------|----------------|-----------------|-----------------|---------------|---------------|
  0xf7 +        length of   128 +length of    txHash           128 +length of   currency         128 +length of    availableBalance  183 +length of  signarture
  1 Bytes       total data  txHash                             currency                          availableBalance                    signarture
  represent                 (32 Bytes)                         (20 Bytes)                        (32 Bytes)                          (66 Bytes)
  length of
  total data      
```
## 掛單
#### Request Parameters
| Parameter        |  Length                |  Code    | Required | Description |
| ---------        | ---------------------- | -------- | -------- | ----------- |
| transactionType  | 2 Bytes  (128+2 =130)  |  0x82    | Yes      | 交易類型: limit、market |
| sourceCurrency   | 20 Bytes (128+20=148)  |  0x94    | Yes      | 來源幣種 |
| sourceAmount     | 32 Bytes (128+32=160)  |  0xa0    | Yes      | 來源金額 |
| targetCurrency   | 20 Bytes (128+20=148)  |  0x94    | Yes      | 來源幣種 |
| targetAmount     | 32 Bytes (128+32=160)  |  0xa0    | Yes      | 來源金額 |
| timestamp        | 8  Bytes (128+8 =148)  |  0x88    | Yes      | 委託時間 |
| signarture       | 66 Bytes (128+66=249)  |  0xf9    | Yes      | 簽署人: 簽署人: User |

| Parameter        |  Length                |  Code    | 
| ---------        | ---------------------- | -------- | 
| Total data Length| 180 Bytes              |  0xb4    |

#### JSON data
```
let json = {
  "transactionType": "limit",
  "sourceCurrency": "ETH",
  "sourceAmount": "1",
  "targetCurrency": "USDT",
  "targetAmount": "1213.1",
  "timestamp": "1664954245127",
  "signarture": "",
}
```
#### RLP encoded data //++TODO
- RLP data 順序: [sourceCurrency, sourceAmount, targetCurrency, targetAmount, transactionType, timestamp, signarture]
```
  f8            b4          a0                1234567.......F  94               1234567.......F  a0                1234567.......F   94               1234567.......F  a0                1234567.......F   f9
|-------------|-----------|-----------------|----------------|----------------|----------------|-----------------|-----------------|----------------|----------------|-----------------|----------------|----------------|---------------|
  0xf7 +        length of   128 +length of    txHash           128 +length of   sourceCurrency   128 +length of    sourceAmount      128 +length of   targetCurrency   128 +length of    targetAmount     183 +length of  signarture
  1 Bytes       total data  txHash                             sourceCurrency                    sourceAmount                        targetCurrency                    targetAmount                       signarture
  represent                 (32 Bytes)                         (20 Bytes)                        (32 Bytes)                          (20 Bytes)                        (32 Bytes)                         (66 Bytes)
  length of
  total data      
```
#### 簽名資料
```
const order = [
     {"name": "transactionType", "type": "string"},  // ++ to be checked
     {"name": "sourceCurrency", "type": "address"}
     {"name": "sourceAmount", "type": "uint256"}
     {"name": "targetCurrency", "type": "address"}
     {"name": "targetAmount", "type": "uint256"}
     {"name": "timestamp", "type": "uint256"},
];
const message = {
    transactionType: "limit",
    sourceCurrency: "ETH",
    sourceAmount: "1",
    targetCurrency: "USDT",
    targetAmount: "1213.1",
    timestamp": "1664954245127",
};
const data = JSON.stringify({
    types: {
        EIP712Domain: domain,
        Order: order,
    },
    domain: domainData,
    primaryType: "Order",
    message: message
});
```
## 掛單收據
#### Request Parameters
| Parameter        |  Length                |  Code    | Required | Description |
| ---------        | ---------------------- | -------- | -------- | ----------- |
| txHash           | 32 Bytes (128+32=160)  |  0xa0    | Yes      | 掛單證明 transaction hash （unique key) |
| currency         | 20 Bytes (128+20=148)  |  0x94    | Yes      | 交易幣種 |
| availableBalance | 32 Bytes (128+32=160)  |  0xa0    | Yes      | 該幣種鎖定餘額 |
| lockedBalance    | 32 Bytes (128+32=160)  |  0xa0    | Yes      | 該幣種可用餘額 |
| signarture       | 66 Bytes (128+66=249)  |  0xf9    | Yes      | 簽署人: Tidebit operator(行員） |

| Parameter        |  Length                |  Code    | 
| ---------        | ---------------------- | -------- | 
| Total data Length| 182 Bytes              |  0xb6    |

#### JSON data
```
let json = {
  "signarture": "",
  "txHash": "0x715c8fda4545d545b87627a2271b60c5376dd57b141ab57361cd03a762252510",
  "currency": "ETH",
  "availableBalance": "98",
  "lockedBalance": "1",
}
```
#### RLP encoded data 
- RLP data 順序: [txHash, currency, availableBalance, lockedBalance, signarture]
```
  f8            b6          a0                1234567.......F  94               1234567.......F  a0                1234567.......F   a0                1234567.......F  f9
|-------------|-----------|-----------------|----------------|----------------|----------------|-----------------|-----------------|-----------------|-----------------|---------------|---------------|
  0xf7 +        length of   128 +length of    txHash           128 +length of   currency         128 +length of    availableBalance  128 +length of    lockedBalance     183 +length of  signarture
  1 Bytes       total data  txHash                             currency                          availableBalance                    lockedBalance                       signarture
  represent                 (32 Bytes)                         (20 Bytes)                        (32 Bytes)                          (32 Bytes)                          (66 Bytes)
  length of
  total data      
```
## 取消掛單
- signarture 簽署人: User
- Transaction hash (unique key)
- 交易類型: 取消掛單
| Parameter        |  Length                |  Code    | Required | Description |
| ---------        | ---------------------- | -------- | -------- | ----------- |
| transactionType  | 2 Bytes  (128+2 =130)  |  0x82    | Yes      | 交易類型: cancel |
| txHash           | 32 Bytes (128+32=160)  |  0xa0    | Yes      | 掛單證明 transaction hash （unique key) |
| signarture       | 66 Bytes (128+66=249)  |  0xf9    | Yes      | 簽署人: 簽署人: User |

| Parameter        |  Length                |  Code    | 
| ---------        | ---------------------- | -------- | 
| Total data Length| 100 Bytes              |  0x64    |
```
let json = {
  "transactionType": "cancel",
  "txHash": "0x27a2271b60c5376dd57b141a715c8fda4545d545b876b57361cd03a762252510",
  "signarture": "",
}
```
#### RLP encoded data //++TODO
- RLP data 順序: [transactionType, txHash, signarture]
```
  f8            64          82                0001             a0                1234567.......F  f9
|-------------|-----------|-----------------|----------------|-----------------|-----------------|---------------|---------------|
  0xf7 +        length of   128 +length of    transactionType  128 +length of    txHash           183 +length of  signarture
  1 Bytes       total data  transactionType   is deposit       txHash                             signarture
  represent                 (2 Bytes)                          (32 Bytes)                         (66 Bytes)
  length of
  total data      
```
## 取消掛單收據
#### Request Parameters
| Parameter        |  Length                |  Code    | Required | Description |
| ---------        | ---------------------- | -------- | -------- | ----------- |
| txHash           | 32 Bytes (128+32=160)  |  0xa0    | Yes      | 取消掛單證明 transaction hash （unique key) |
| currency         | 20 Bytes (128+20=148)  |  0x94    | Yes      | 交易幣種 |
| availableBalance | 32 Bytes (128+32=160)  |  0xa0    | Yes      | 該幣種鎖定餘額 |
| lockedBalance    | 32 Bytes (128+32=160)  |  0xa0    | Yes      | 該幣種可用餘額 |
| signarture       | 66 Bytes (128+66=249)  |  0xf9    | Yes      | 簽署人: Tidebit operator(行員） |

| Parameter        |  Length                |  Code    | 
| ---------        | ---------------------- | -------- | 
| Total data Length| 182 Bytes              |  0xb6    |
#### JSON data
```
let json = {
  "txHash": "0x6dd57b141a715c8fda45427a2271b60c5375d545b876b57361cd03a762252510",
  "currency": "ETH",
  "availableBalance": "99",
  "lockedBalance": "0",
  "signarture": "",
}
```
- RLP data 順序: [txHash, currency, availableBalance, lockedBalance, signarture]
```
  f8            b6          a0                1234567.......F  94               1234567.......F  a0                1234567.......F   a0                1234567.......F  f9
|-------------|-----------|-----------------|----------------|----------------|----------------|-----------------|-----------------|-----------------|-----------------|---------------|---------------|
  0xf7 +        length of   128 +length of    txHash           128 +length of   currency         128 +length of    availableBalance  128 +length of    lockedBalance     183 +length of  signarture
  1 Bytes       total data  txHash                             currency                          availableBalance                    lockedBalance                       signarture
  represent                 (32 Bytes)                         (20 Bytes)                        (32 Bytes)                          (32 Bytes)                          (66 Bytes)
  length of
  total data      
```

- [ref](https://learnblockchain.cn/2019/04/24/token-EIP712)
