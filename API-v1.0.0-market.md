# listTickers
 - description: available tickers provide by TideBit-DeFi, all tickers' base unit is USDT
 
## Request
### Request url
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
## Response
### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | (ITickerData)[] \| null| response data |
### Response Example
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


# listDepositCryptocurrencies
 - description: depositable currencies provided by TideBit-DeFi
## Request
### Request url
```typescript=
GET /api/market/deposit-currencies
```

### Request Example
list Deposit Cryptocurrencies
```typescript=
GET /api/market/deposit-currencies
```
## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | (ICryptocurrency)[] \| null| response data |

### Response Example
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

# listWithdrawCryptocurrencies
 - description: withdrawable currencies provided by TideBit-DeFi
## Request
### Request url
```typescript=
GET /api/market/withdraw-currencies
```
### Request Example
list Withdraw Cryptocurrencies
```typescript=
GET /api/market/withdraw-currencies
```
## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | (ICryptocurrency)[] \| null| response data |

### Response Example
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

# getCandlestickData
 - description: Retrieve the candlestick chart data of a ticker. Charts are returned in groups based on the requested bar.
## Request
### Request url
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
## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | (ICandlestickData)[] \| null| response data |

### Response Example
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
        {
            "x": "Tue Mar 14 2023 16:46:17 GMT+0800 (China Standard Time)",
            "y": [
                1620.74,
                1620.67,
                1544.09,
                1589.73
            ]
        },
        {
            "x": "Tue Mar 14 2023 16:47:17 GMT+0800 (China Standard Time)",
            "y": [
                1620.74,
                1620.67,
                1544.09,
                1589.73
            ]
        },
        {
            "x": "Tue Mar 14 2023 16:48:17 GMT+0800 (China Standard Time)",
            "y": [
                1620.74,
                1620.67,
                1544.09,
                1589.73
            ]
        },
        {
            "x": "Tue Mar 14 2023 16:49:17 GMT+0800 (China Standard Time)",
            "y": [
                1620.74,
                1620.67,
                1544.09,
                1589.73
            ]
        },
        {
            "x": "Tue Mar 14 2023 16:50:17 GMT+0800 (China Standard Time)",
            "y": [
                1620.74,
                1620.67,
                1544.09,
                1589.73
            ]
        },
        {
            "x": "Tue Mar 14 2023 16:51:17 GMT+0800 (China Standard Time)",
            "y": [
                1620.74,
                1620.67,
                1544.09,
                1589.73
            ]
        },
        {
            "x": "Tue Mar 14 2023 16:52:17 GMT+0800 (China Standard Time)",
            "y": [
                1620.74,
                1620.67,
                1544.09,
                1589.73
            ]
        },
        {
            "x": "Tue Mar 14 2023 16:53:17 GMT+0800 (China Standard Time)",
            "y": [
                1620.74,
                1620.67,
                1544.09,
                1589.73
            ]
        },
        {
            "x": "Tue Mar 14 2023 16:54:17 GMT+0800 (China Standard Time)",
            "y": [
                1620.74,
                1620.67,
                1544.09,
                1589.73
            ]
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
    "payload": null
}
```

# getCFDQuotation
- description: 
## Request
### Request url
```typescript
GET /api/market/quotaion
```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| symbol    | string  | ticker id   | true     | ETH |

### Request Example

```typescript
GET /api/market/quotaion?symbol=ETH
```
## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | IQuotation \| null| response data |

### Response Example
- 成功的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": "get quotation of ticker",
    "payload": {
        ticker: "ETH",
        targetAsset: "USDT",
        uniAsset: "ETH",
        price: 15208.1,
        deadline: 1678962340,
        signature: '0x',
  },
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
# getTickerHistory
- description: 
## Request
### Request url
```typescript
GET /api/market/tickerhistory
```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| symbol    | string  | ticker id   | true     | ETH |
| timespan  | string  | current support timespan: 1m/3m/5m/15m/30m/1H/4H/12H/1D | false | 1m |
| limit     | integer | maximum length of candlestick data. maximum: 50, minimum: 0. | false | 50 |

### Request Example

```typescript
GET /api/market/tickerhistory?symbol=ETH&timespan=1m&limit=50
```
## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | ITickerHistory[] \| null| response data |

### Response Example
- 成功的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": "list history of ticker's open price",
    "payload": [
        {
            data: "Thu Mar 16 2023 18:25:30 GMT+0800 (China Standard Time)",
            open: "15208.1"
        },
        {
            data: "Thu Mar 16 2023 18:26:30 GMT+0800 (China Standard Time)",
            open: "15208.1"
        },
        {
            data: "Thu Mar 16 2023 18:27:30 GMT+0800 (China Standard Time)",
            open: "15218.1"
        },
        {
            data: "Thu Mar 16 2023 18:28:30 GMT+0800 (China Standard Time)",
            open: "15218.1"
        },
        {
            data: "Thu Mar 16 2023 18:29:30 GMT+0800 (China Standard Time)",
            open: "15218.1"
        },
        {
            data: "Thu Mar 16 2023 18:30:30 GMT+0800 (China Standard Time)",
            open: "15218.1"
        },
        {
            data: "Thu Mar 16 2023 18:31:30 GMT+0800 (China Standard Time)",
            open: "15218.1"
        },
        {
            data: "Thu Mar 16 2023 18:32:30 GMT+0800 (China Standard Time)",
            open: "15218.1"
        },
        {
            data: "Thu Mar 16 2023 18:33:30 GMT+0800 (China Standard Time)",
            open: "15218.1"
        },
        {
            data: "Thu Mar 16 2023 18:34:30 GMT+0800 (China Standard Time)",
            open: "15218.1"
        },
    ],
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
# getGuaranteedStopFeePercentage
- description: 
## Request
### Request url
```typescript
GET /api/market/stopfeepercentage
```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |

### Request Example

```typescript
GET /api/market/stopfeepercentage
```
## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | number \| null| response data |

### Response Example
- 成功的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": "get quotation of ticker",
    "payload": 0.0015,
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