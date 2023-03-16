# listHistories
 - descriptions: retrive user order records, including order modification records, for example: cfd order can be create, update and close.
## Request
### Request url
```typescript
GET /api/user/histories
```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| ordertype | string  | TideBit-DeFi currently support 3 types of order: 'CFD', 'DEPOSIT', 'WITHDRAW' | false | null |
| limit     | integer | maximum records of user histories | false | 100 |

### Request Example
list User Histories
```typescript
GET /api/user/histories?limit=100
```
## Response
### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | (IApplyCFDOrder \| IApplyDepositOrder \| IApplyWithdrawOrder)[] \| null| response data |


### Response Example
- 成功的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": "list Histories",
    "payload": [
        {
            "orderType": "DEPOSIT",
            "createTimestamp": "1678867472",
            "targetAsset": "ETH",
            "targetAmount": "2",
            "decimals": "18",
            "to": "0xdAC17F958D2ee523a2206206994597C13D831ec7",
            "remark": "",
            "fee": "0",
        },
        {
            "orderType": "CFD",
            "type":"CREATE",
            "data":
            {
                "ticker":"ETH",
                "amount":1.8,
                "typeOfPosition":"BUY",
                "leverage":5,
                "price":1084,
                "targetAsset":"ETH",
                "uniAsset":"USDT",
                "margin":{
                    "asset":"BTC",
                    "amount":82
                },
                "takeProfit":74521,
                "stopLoss":25250,
                "fee":0,
                "quotation":{
                    "ticker":"ETH",
                    "targetAsset":"ETH",
                    "uniAsset":"USDT",
                    "price":2463,
                    "deadline":1678867870,
                    "signature":"0x12344ba022cd36c73f40931a0c19461366827b2hjsd247a2bff3deb839553aa84b298439d1601a1259142f6d01298288ef43c658dc89f9832fcfc6abb114ce771c"
                },
                "liquidationPrice":9958,
                "liquidationTime":1678954255
            },
            "signature":"0x574ceba022cd36c73f40931a0c19461366827b2hjsd247a2bff3deb839553aa84b298439d1601a1259142f6d01298288ef43c658dc89f9832fcfc6abb114ce771c"
        },
        {
            "type":"UPDATE",
            "data":{
                "orderId":"TB202331533ETH",
                "takeProfit":46114,
                "stopLoss":736,
                "guaranteedStop":false,
                "guaranteedStopFee":0.77
            },
            "signature":"0x574ceba022cd36c73f40931a0c19461366827b2de81b47a2bff3deb839553aa84b298439d1601a3059142f6d01298288ef43c658dc89f9832fcfc6abb114ce771c"
        },
        {
            "type":"CLOSE",
            "data":{
                "orderId":"TB202331533ETH",
                "closePrice":3437,
                "quotation":{
                    "ticker":"ETH",
                    "targetAsset":"ETH",
                    "uniAsset":"USDT",
                    "price":7487,
                    "deadline":1678868490,
                    "signature":"0xcdcf34ba022cd36c73f40931a0c19461366827b2hjsd247a2bff3deb839553aa84b298439d1601a1259142f6d01298288ef43c658dc89f9832fcfc6abb114ce771c"
                },
                "closeTimestamp":1678954875
            },
            "signature":"0xdbc17fa022cd36c73f40931a0c19461366827b2hjsd247a2bff3deb839553aa84b298439d1601a1259142f6d01298288ef43c658dc89f9832fcfc6abb114ce771c"
        },
        {
        "orderType":"WITHDRAW",
            "createTimestamp":1678868818,
            "targetAsset":"ETH",
            "targetAmount":0.2,
            "to":"0xdAC17F958D2ee523a2206206994597C13D831ec7",
            "remark":"",
            "fee":0,
            "signature":"0xhfe123a022cd36c73f40931a0c19461366827b2hjsd247a2bff3deb839553aa84b298439d1601a1259142f6d01298288ef43c658dc89f9832fcfc6abb114ce771c"
        }
    ]
}
```
- 失敗的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": false,
    "code":  "01000000",
    "message": "internal server error",
    "payload": null
}
```

# addFavoriteTickers
 - descriptions:
## Request
### Request url
```typescript
PUT /api/users/tickers
```
### body
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |

### Request Example
```typescript

```
## Response
### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | ITickerData[]      | response data |

### Response Example
- 成功的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": -,
    "payload": -,
  ...
]
}
```
- 失敗的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": false,
    "code":  "09000000",
    "message": "bad input parameterr",
    "payload": null
}
```

# removeFavoriteTickers
 - descriptions:
## Request
### Request url
```typescript
PUT /api/users/tickers
```
### body
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |

### Request Example
```typescript

```
## Response
### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | ITickerData[]      | response data |

### Response Example
- 成功的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": -,
    "payload": -,
  ...
]
}
```
- 失敗的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": false,
    "code":  "09000000",
    "message": "bad input parameterr",
    "payload": null
}
```

# listBalances
 - descriptions:
## Request
### Request url
```typescript
GET /api/users/balances
```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |

### Request Example
```typescript

```
## Response
### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | IBalance[]      | response data |

### Response Example
- 成功的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": -,
    "payload": -,
  ...
]
}
```
- 失敗的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": false,
    "code":  "09000000",
    "message": "bad input parameterr",
    "payload": null
}
```

# sendEmailCode
- description: 
## Request
### Request url
```typescript

```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |

### Request Example
```typescript

```

## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | - \| null| response data |

### Response Example
- 成功的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": -,
    "payload": -,
  ...
]
}
```
- 失敗的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": false,
    "code":  "09000000",
    "message": "bad input parameterr",
    "payload": null
}
```
# connectEmail
- description: 
## Request
### Request url
```typescript

```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |


### Request Example
```typescript

```
## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | - \| null| response data |

### Response Example
- 成功的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": -,
    "payload": -,
  ...
]
}
```
- 失敗的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": false,
    "code":  "09000000",
    "message": "bad input parameterr",
    "payload": null
}
```
# toggleEmailNotifications
- description: 
## Request
### Request url
```typescript

```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |


### Request Example
```typescript

```
## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | - \| null| response data |

### Response Example
- 成功的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": -,
    "payload": -,
  ...
]
}
```
- 失敗的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": false,
    "code":  "09000000",
    "message": "bad input parameterr",
    "payload": null
}
```
# readNotification
- description: 
## Request
### Request url
```typescript

```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |


### Request Example
```typescript

```
## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | - \| null| response data |

### Response Example
- 成功的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": -,
    "payload": -,
  ...
]
}
```
- 失敗的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": false,
    "code":  "09000000",
    "message": "bad input parameterr",
    "payload": null
}
```
