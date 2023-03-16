# TideBit-DeFi API v1.0.0
# 統一的Response格式
```json
{
  "powerby": "TideBit-DeFi API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "Human-readable medium",
  "payload": {}
}
```

# APIs
## MarketContext
- [listTickers](#listTickers)
- [listDepositCryptocurrencies](#listDepositCryptocurrencies)
- [listWithdrawCryptocurrencies](#listWithdrawCryptocurrencies)
- [getCandlestickData](#getCandlestickData)
- [getCFDQuotation](#getCFDQuotation) 
- [getTickerHistory](#getTickerHistory) 
## UserContext
- [listCFDTrades](#listCFDTrades)
- [addFavoriteTickers](#addFavoriteTickers)
- [removeFavoriteTickers](#removeFavoriteTickers)
- [listBalances](#listBalances)
- [sendEmailCode](#sendEmailCode)
- [connectEmail](#connectEmail)
- [toggleEmailNotifications](#toggleEmailNotifications)
- [readNotification](#readNotification)
- [getCFDTrade](#getCFDTrade)
- [createCFDTrade](#createCFDTrade)
- [updateCFDTrade](#updateCFDTrade)
- [closeCFDTrade](#closeCFDTrade)
- [listDepositTrades](#listDepositTrades)
- [createDepositTrades](#createDepositTrades)
- [createDepositTrades](#createDepositTrades)
- [listWithdrawTrades](#listWithdrawTrades)
- [createWithdrawTrades](#createWithdrawTrades)
## GeneralContext
- [reportIssue](#reportIssue)
- [listNews](#listNews)
- [getNews](#getNews)
- [listCourses](#listCourses)
- [getCourse](#getCourse)
- [listNotifications](#listNotifications)
- [getNotification](#getNotification)
- [listFAQs](#listFAQs)
- [getFAQ](#getFAQ)
- [listJobs](#listJobs) TideBit-DeFi 提供的工作機會
- [getJob](#getJob) TideBit-DeFi 提供的工作細節
- [applyJob](#applyJob) 應徵工作

# Market
 - description: public market data
## listTickers
 - description: available tickers provide by TideBit-DeFi, all tickers' base unit is USDT
### HTTP Request
```typescript
GET /api/market/tickers
```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| timespan  | string  | current support timespan: 1m/3m/5m/15m/30m/1H/4H/12H/1D | false | 1m |
| limit     | integer | maximum length of ticker linegraph data array. maximum: 50, minimum: 0. | false | 50 |

### Request Example
list available tickers
```typescript
GET /api/market/tickers?limit=50&timespan=1m
```
### Response

#### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | (ITickerData)[] \| null| response data |
#### Response Example
- 成功的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": "list available tickers",
    "payload": [
  {
    "currency": "ETH",
    "chain": "1",
    "star": false,
    "starred": false,
    "price": 1620.74,
    "priceChange": 71.52,
    "fluctuating": 4.46,
    "tradingVolume": 281819.863048,
    "tokenImg": "/elements/group_2371.svg",
    "upOrDown": "UP",
    "lineGraphProps": {
      "dataArray": [
        1620.74,
        1620.67,
        1544.09,
        1589.73,
        1575.12,
        1578.42,
        1611.41,
        1584.61,
        1588.98,
        1575.46
      ],
      "strokeColor": [
        "#17BF88",
        "#E86D6D",
        "#E86D6D",
        "#17BF88",
        "#E86D6D",
        "#17BF88",
        "#17BF88",
        "#E86D6D",
        "#17BF88",
        "#E86D6D"
      ],
      "lineGraphWidth": "170",
      "lineGraphWidthMobile": "140"
    }
  },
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
    "payload": {}
}
```

## listDepositCryptocurrencies
 - description: depositable currencies provided by TideBit-DeFi
### HTTP Request
```typescript=
GET /api/market/deposits-currency
```

### Request Example
list Deposit Cryptocurrencies
```typescript=
GET /api/market/deposits-currency
```
### Response

#### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | (ICryptocurrency)[] \| null| response data |

#### Response Example
- 成功的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": "list deposit cryptocurrencies",
    "payload": [
  {
    "id": "ETH",
    "symbol": "ETH",
    "name": "Ethereum",
    "icon": "/elements/group_2371.svg",
    "decimals": 18,
    "contract": "0x",
    "fee": 0
  },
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

## listWithdrawCryptocurrencies
 - description: withdrawable currencies provided by TideBit-DeFi
### HTTP Request
```typescript=
GET /api/market/withdraws-currency
```
### Request Example
list Withdraw Cryptocurrencies
```typescript=
GET /api/market/withdraws-currency
```
### Response

#### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | (ICryptocurrency)[] \| null| response data |

#### Response Example
- 成功的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": "list withdraw cryptocurrencies",
    "payload": [
  {
    "id": "ETH",
    "symbol": "ETH",
    "name": "Ethereum",
    "icon": "/elements/group_2371.svg",
    "decimals": 18,
    "contract": "0x",
    "fee": 0
  },
  ...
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

## getCandlestickData
 - description: Retrieve the candlestick chart data of a ticker. Charts are returned in groups based on the requested bar.
### HTTP Request
```typescript
GET /api/market/candlesticks?symbol=ETH
```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| symbol    | string  | ticker id   | true     | ETH |
| timespan  | string  | current support timespan: 1m/3m/5m/15m/30m/1H/4H/12H/1D | false | 1m |
| limit     | integer | maximum length of candlestick data. maximum: 50, minimum: 0. | false | 50 |

### Request Example
get Candlestick Data
```typescript
GET /api/market/candlesticks?symbol=ETH&timespan=1m&limit=50
```
### Response

#### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | (ICandlestickData)[] \| null| response data |

#### Response Example
- 成功的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": "list Candlestick Data",
    "payload": [
  {
    "x": "Tue Mar 14 2023 16:45:17 GMT+0800 (China Standard Time)",
    "y": [
      1620.74,
      1620.67,
      1544.09,
      1589.73
    ]
  },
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

## getCFDQuotation
- description: 
### HTTP Request
```typescript

```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |


### Request Example

```typescript

```
### Response

#### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | - \| null| response data |

#### Response Example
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
## getTickerHistory
- description: 
### HTTP Request
```typescript

```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |


### Request Example

```typescript

```
### Response

#### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | - \| null| response data |

#### Response Example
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
# User
## listHistories
 - descriptions: retrive user order records, including order modification records, for example: cfd order can be create, update and close.
### HTTP Request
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
### Response
#### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | (IApplyCFDOrder \| IApplyDepositOrder \| IApplyWithdrawOrder)[] \| null| response data |


#### Response Example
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

## addFavoriteTickers
### tag
  - users
### HTTP Request
```typescript
PUT /api/users/tickers
```
### body
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |

### Response
#### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | ITickerData[]      | response data |

## removeFavoriteTickers
### tag
  - users
### HTTP Request
```typescript
PUT /api/users/tickers
```
### body
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |

### Response
#### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | ITickerData[]      | response data |

## listBalances
### tag
  - users
### HTTP Request
```typescript
GET /api/users/balances
```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |

### Response
#### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | IBalance[]      | response data |

## sendEmailCode
- description: 
### HTTP Request
```typescript

```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |


### Request Example

```typescript

```
### Response

#### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | - \| null| response data |

#### Response Example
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
## connectEmail
- description: 
### HTTP Request
```typescript

```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |


### Request Example

```typescript

```
### Response

#### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | - \| null| response data |

#### Response Example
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
## toggleEmailNotifications
- description: 
### HTTP Request
```typescript

```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |


### Request Example

```typescript

```
### Response

#### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | - \| null| response data |

#### Response Example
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
## readNotification
- description: 
### HTTP Request
```typescript

```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |


### Request Example

```typescript

```
### Response

#### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | - \| null| response data |

#### Response Example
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
# Trades
## listCFDTrades
- description: 
### HTTP Request
```typescript
GET /api/trades/cfds
```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| state     | string  | --  | false  | --  |

### Request Example
```typescript
GET /api/trades/cfds?limit=100
```
### Response
#### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | IAcceptedCFDOrder[] \| null| response data |

## getCFDTrade
### tag
- description: 
### HTTP Request
```typescript
GET /api/trades/cfds/[:id]
```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| state     | string  | --  | false  | --  |

### Request Example
```typescript
GET /api/trades/cfds/20230316ETH
```
### Response
#### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | IAcceptedCFDOrder \| null| response data |

## createCFDTrade
- description: 
### HTTP Request
```typescript
POST /api/trades/cfds
```
### body
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |

### Request Example
```typescript

```
### Response
#### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | IAcceptedCFDOrder \| null| response data |

## updateCFDTrade
- description: 
### HTTP Request
```typescript
PUT /api/trades/cfds/[:id]
```
### body
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| type      | string  | apply update CFD order| true | UPDATE |

### Request Example
```typescript

```
### Response
#### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | IAcceptedCFDOrder \| null| response data |

## closeCFDTrade
- description: 
### HTTP Request
```typescript
PUT /api/trades/cfds/[:id]
```
### body
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| type      | string  | apply close CFD order| true | CLOSE |

## listDepositTrades
- description: 
### HTTP Request
```typescript
GET /api/trades/deposits
```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |

### Response
#### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | IAcceptedDepositOrder[] \| null| response data |

## createDepositTrades
- description: 

### HTTP Request
```typescript
POST /api/trades/deposits
```
### body
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |

### Response
#### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | IAcceptedDepositOrder[] \| null| response data |

## listWithdrawTrades
- description: 
### HTTP Request
```typescript
GET /api/trades/withdraws
```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |

### Response
#### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | IAcceptedWithdrawOrder[] \| null| response data |

## createWithdrawTrades
- description: 
### HTTP Request
```typescript
POST /api/trades/withdraws
```
### body
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |

### Response
#### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | IAcceptedWithdrawOrder[] \| null| response data |


# General
## reportIssue
- description: 
### HTTP Request
```typescript

```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |


### Request Example

```typescript

```
### Response

#### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | - \| null| response data |

#### Response Example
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
## listNews
- description: 
### HTTP Request
```typescript

```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |


### Request Example

```typescript

```
### Response

#### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | - \| null| response data |

#### Response Example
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
## getNews
- description: 
### HTTP Request
```typescript

```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |


### Request Example

```typescript

```
### Response

#### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | - \| null| response data |

#### Response Example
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
## listCourses
- description: 
### HTTP Request
```typescript

```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |


### Request Example

```typescript

```
### Response

#### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | - \| null| response data |

#### Response Example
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
## getCourse
- description: 
### HTTP Request
```typescript

```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |


### Request Example

```typescript

```
### Response

#### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | - \| null| response data |

#### Response Example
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
## listNotifications
- description: 
### HTTP Request
```typescript

```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |


### Request Example

```typescript

```
### Response

#### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | - \| null| response data |

#### Response Example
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
## getNotification
- description: 
### HTTP Request
```typescript

```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |


### Request Example

```typescript

```
### Response

#### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | - \| null| response data |

#### Response Example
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
## listFAQs
- description: 
### HTTP Request
```typescript

```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |


### Request Example

```typescript

```
### Response

#### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | - \| null| response data |

#### Response Example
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
## getFAQ
- description: 
### HTTP Request
```typescript

```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |


### Request Example

```typescript

```
### Response

#### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | - \| null| response data |

#### Response Example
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
## listJobs TideBit-DeFi 提供的工作機會
- description: 
### HTTP Request
```typescript

```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |


### Request Example

```typescript

```
### Response

#### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | - \| null| response data |

#### Response Example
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
## getJob TideBit-DeFi 提供的工作細節
- description: 
### HTTP Request
```typescript

```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |


### Request Example

```typescript

```
### Response

#### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | - \| null| response data |

#### Response Example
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
## applyJob 應徵工作
- description: 
### HTTP Request
```typescript

```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |


### Request Example

```typescript

```
### Response

#### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | - \| null| response data |

#### Response Example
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

# components:
## schemas:
### ITickerData
```typescript=
interface ITickerData {
  currency: string;
  chain: string;
  star: boolean;
  starred: boolean;
  price: number;
  upOrDown: ITrend;
  priceChange: number;
  fluctuating: number;
  tradingVolume: string;
  tokenImg: string;
  lineGraphProps: ILineGraphProps;
}

type ITrend = "UP" | "DOWN" | "EQUAL"

interface ILineGraphProps {
  dataArray?: number[];
  strokeColor?: string[];
  lineGraphWidth?: string;
  lineGraphWidthMobile?: string;
}
```
### IApplyOrder
```typescript=
interface IApplyOrder {
  signature?: string;
}

```
### IApplyCFDOrder
```typescript=
interface IApplyCFDOrder extends IApplyOrder{
    orderType: IOrderType;
    type: ICFDOrderType;
    data: ApplyCFDOrderData;
}

type IOrderType = 'CFD' | 'DEPOSIT' | 'WITHDRAW' | 'SPOT';

type ICFDOrderType = "CREATE" | "UPDATE" | "CLOSE"

type ApplyCFDOrderData =
  | IApplyCreateCFDOrderData
  | IApplyUpdateCFDOrderData
  | IApplyCloseCFDOrderData;

interface IApplyCreateCFDOrderData {
  ticker: string;
  quotation: IQuotation; // 報價單
  typeOfPosition: ITypeOfPosition;
  price: number;
  amount: number;
  targetAsset: string;
  uniAsset: string; // 計價單位(++TODO 有拼錯嗎？)
  margin: IMargin;
  leverage: number;
  liquidationPrice: number; // 強制平倉價格
  liquidationTime: number;
  guaranteedStop?: boolean;
  guaranteedStopFee?: number;
  createTimestamp?: number;
  takeProfit?: number;
  stopLoss?: number;
  fee: number;
  remark?: string;
}
  
interface IApplyUpdateCFDOrderData {
  orderId: string;
  takeProfit?: number;
  stopLoss?: number;
  guaranteedStop?: boolean;
  guaranteedStopFee?: number;
}
    
interface IApplyCloseCFDOrderData {
  orderId: string;
  closePrice: number;
  quotation: IQuotation;
  closeTimestamp?: number;
}
  
type ITypeOfPosition = 'BUY' | 'SELL';
    
interface IQuotation {
  ticker: string;
  targetAsset: string;
  uniAsset: string;
  price: number;
  deadline: number;
  signature: string;
}

interface IMargin {
  asset: string;
  amount: number;
}


```
### IApplyDepositOrder
```typescript=
interface IApplyDepositOrder extends IApplyOrder {
  orderType: IOrderType;
  createTimestamp?: number;
  targetAmount: number;
  targetAsset: string; 
  decimals: number; 
  to: string; 
  remark: string;
  fee: number;
}
```
### IApplyWithdrawOrder
```typescript=
interface IApplyWithdrawOrder extends IApplyOrder {
  orderType: IOrderType;
  createTimestamp?: number;
  targetAsset: string;
  targetAmount: number;
  to: string;
  remark?: string;
  fee: number;
}
```
### IAcceptedOrder
```typescript=
interface IAcceptedOrder {
  id: string;
  orderType: IOrderType;
  createTimestamp: number;
  orderStatus: IOrderStatusUnion;
}
```
### IAcceptedCFDOrder
```typescript=
interface IAcceptedCFDOrder extends IAcceptedOrder {
  ticker: string;
  state: IOrderState;
  typeOfPosition: ITypeOfPosition;
  targetAsset: string;
  uniAsset: string;
  openPrice: number;
  amount: number;
  leverage: number;
  margin: IMargin;
  takeProfit?: number;
  stopLoss?: number;
  fee: number;
  guaranteedStop: boolean;
  guaranteedStopFee?: number;
  liquidationPrice: number;
  liquidationTime: number;
  closePrice: number;
  closeTimestamp?: number;
  closedType?: ICFDClosedType;
  forcedClose?: boolean;
  remark?: string;
}

type ICFDClosedType =
  | 'SCHEDULE'
  | 'FORCED_LIQUIDATION'
  | 'STOP_LOSS'
  | 'TAKE_PROFIT'
  | 'BY_USER';

type IOrderState = 'OPENING' | 'CLOSED' | 'FREEZED';
```
### IAcceptedDepositOrder
```typescript=
interface IAcceptedDepositOrder extends IAcceptedOrder {
  targetAsset: string;
  targetAmount: number;
  decimals: number;
  to: string;
  remark?: string;
  fee: number;
}
```
### IAcceptedWithdrawOrder
```typescript=
interface IAcceptedWithdrawOrder extends IAcceptedOrder {
  targetAsset: string;
  targetAmount: number;
  to: string;
  remark?: string;
  fee: number;
}
```
### ICryptocurrency
```typescript=
interface ICryptocurrency {
  id: string;
  icon: string; // svg src
  symbol: string; // USDT
  name: string; // Tether
  decimals: number; // decimal places
  contract: string;
  fee: number;
}
```
### ICandlestickData
```typescript=
interface ICandlestickData {
  x: Date;
  open: number;
  high: number;
  low: number;
  close: number;
}
```