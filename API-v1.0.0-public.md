# Share CFD
- description: share cfd trade
## Request
### Request url
```typescript
GET /public/shared/cfd/:id
```
### params
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| id     | string| CFD id  | true | - |


### Request Example
```typescript=
GET /public/shared/cfd/0x7b00fb9554119
```
## Response
### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | CFDOrder \| null| response data |
### Response Example
- 成功的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": "result of shared CFD trade",
    "payload":{
        "orderType": "CFD",
        "id": "0x7b00fb9554119",
        "txhash": "0xe7a77f1a7baab",
        "orderStatus": "PROCESSING",
        "state": "OPENING",
        "ticker": "ETH-USDT",
        "targetAsset": "ETH",
        "targetAssetName": "Ethereum"
        "unitAsset": "USDT",
        "userName": "0xfc657dAf7D901982a75ee4eCD4bDCF93bd767CA4",
        "userReferCode": "63shq1",
        "margin": {
            "amount": 1,
            "asset": "USDT"
        },
        "openPrice": 1995,
        "closePrice": 1995,
        "amount": 0.00075,
        "fee": 0,
        "typeOfPosition": "SELL",
        "leverage": 5,
        "guaranteedStop": false,
        "liquidationPrice": 1706.0036283,
        "liquidationTime": 1682586722,
        "share": true,
        "updatedTimestamp": 1684225444,
        "createTimestamp": 1684225444,
        "closeTimestamp": 1684225444,
    }
}
```
- 失敗的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": false,
    "code":  "09000000",
    "message": "bad input parameter",
    "payload": null
}
```