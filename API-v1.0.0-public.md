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
        "state": "CLOSED",
        "ticker": "ETH-USDT",
        "userAddress": "0xfc657dAf7D901982a75ee4eCD4bDCF93bd767CA4",
        "targetAsset": "ETH",
        "unitAsset": "USDT",
        "margin": {
            "amount": 1,
            "asset": "USDT"
        },
        "openPrice": 1995,
        "amount": 0.00075,
        "fee": 0,
        "typeOfPosition": "SELL",
        "leverage": 5,
        "guaranteedStop": false,
        "liquidationPrice": 1706.0036283,
        "liquidationTime": 1682586722,
        "share": false,
        "updatedTimestamp": 1684229674,
        "createTimestamp": 1684225444,
        "closePrice": 1885.8700549999999,
        "closedType": "TAKE_PROFIT",
        "closeTimestamp": 1684229674,
        "forcedClose": false,
        "pnl": {
            "type": "PROFIT",
            "value": 0.08184745875000021
        },
        "targetAssetName": "Ethereum",
        "userName": "0xfc657dAf7D901982a75ee4eCD4bDCF93bd767CA4",
        "userReferCode": "TODO: userReferCode"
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
# getWebsiteReserve
- description: get reservation and user holdings of website
## Request
### Request url
```typescript
GET /public/reserve
```
### params
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
|       |  |    |   |  |


### Request Example
```typescript=
GET /public/reserve
```
## Response
### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | IWebsiteReserve | response data |

#### IWebsiteReserve
```typescript
interface IWebsiteReserve {
  [currency: string]: {
    currency: string,
    reserveRatio: number,
    TideBit_user_asset_holdings: string;
    TideBit_wallet_assets: string;
  };
}

```
### Response Example
- 成功的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": "result of shared CFD trade",
    "payload": {
      "USDT": {
        "currency": "USDT",
        "reserveRatio": 0,
        "TideBit_user_asset_holdings": "0",
        "TideBit_wallet_assets": "0",
      },
      "BTC": {
        "currency": 'BTC',
        "reserveRatio": 0,
        "TideBit_user_asset_holdings": "0",
        "TideBit_wallet_assets": "0",
      },
      "ETH": {
        "currency": 'ETH',
        "reserveRatio": 0,
        "TideBit_user_asset_holdings": "0",
        "TideBit_wallet_assets": "0",
      },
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