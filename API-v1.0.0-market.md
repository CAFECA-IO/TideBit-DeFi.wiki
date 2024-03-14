# listTickers
 - description: available tickers provide by TideBit-DeFi, all tickers' base unit is USDT
 
## Request
### Request url
```typescript
GET /api/v1/market/tickers
```
### Parameters
| name      |   type    | description | required | default |
| --------  | --------- | ----------- | -------- | ------- |
| instId    |   string  | If an instId is provided in the query, the system will return ticker data for that specific instId. If no instId is specified, ticker data for all instIds will be returned. | false | undefined |
| begin     | timestamp | API will return tickers which was after this timestamp, timestamp present  by second is recommended, if timestamp isprecent by millisecond, it will be floor down to second | false | 0 (1970/1/1 0:0:0) |
| end.      | timestamp | API will return tickers which was before this timestamp, timestamp present  by second is recommended, if timestamp isprecent by millisecond, it will be floor down to second | false | Infinity |
| timespan  |   string  | current support timespan: 1m/3m/5m/15m/30m/1H/4H/12H/1D | false | 1m |
| limit     |  integer  | maximum length of ticker linegraph data array. maximum: Infinity, minimum: 0. | false | 50 |

### Request Example
list available tickers
```typescript
GET /api/v1/market/tickers?instId=ETH-USDT&timeSpan=1m&begin=1710382500&end=1710382598&limit=10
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
#### 成功的回傳
> 如果不填入`instId` (或是填入系統不存在的 `instId`) 都會回傳全部`instId`種類的ticker 
```
/api/v1/market/tickers
```

```json
{
    "success": true,
    "code": "00000000",
    "data": [
        {
            "instId": "ETH-USDT",
            "currency": "ETH",
            "name": "Ethereum",
            "tokenImg": "/asset_icon/eth.svg",
            "whitePaperLink": "https://ethereum.org/en/whitepaper/",
            "websiteLink": "https://ethereum.org",
            "publishTime": "2015-07-30",
            "publishAmount": 115000000,
            "decimal": 18,
            "rank": 2,
            "baseUnit": "ETH",
            "quoteUnit": "USDT",
            "price": "3986.45",
            "priceChange": "-30.27",
            "upOrDown": "DOWN",
            "fluctuating": "-0.7593222039659342",
            "tradingVolume": "138977.919068",
            "star": false,
            "starred": false,
            "lineGraphProps": {
                "dataArray": [
                    3986.87,
                    3986.45
                ]
            }
        },
        {
            "instId": "BTC-USDT",
            "currency": "BTC",
            "name": "Bitcoin",
            "tokenImg": "/asset_icon/btc.svg",
            "whitePaperLink": "https://bitcoin.org/bitcoin.pdf",
            "websiteLink": "https://bitcoin.org",
            "publishTime": "2009-01-09",
            "publishAmount": 21000000,
            "decimal": 8,
            "rank": 1,
            "baseUnit": "BTC",
            "quoteUnit": "USDT",
            "price": "72840",
            "priceChange": "810",
            "upOrDown": "UP",
            "fluctuating": "1.1120263591433279",
            "tradingVolume": "11913.80880601",
            "star": false,
            "starred": false,
            "lineGraphProps": {
                "dataArray": [
                    72849.4,
                    72840.1
                ]
            }
        }
    ]
}
```

> 如果填入 `instId`
```
/api/{{tbd_api_version}}/market/tickers?instId=ETH-USDT&timeSpan=1m&begin=1710383000&limit=10&end=1710383143
```

```json
{
    "success": true,
    "code": "00000000",
    "data": [
        {
            "instId": "ETH-USDT",
            "currency": "ETH",
            "name": "Ethereum",
            "tokenImg": "/asset_icon/eth.svg",
            "whitePaperLink": "https://ethereum.org/en/whitepaper/",
            "websiteLink": "https://ethereum.org",
            "publishTime": "2015-07-30",
            "publishAmount": 115000000,
            "decimal": 18,
            "rank": 2,
            "baseUnit": "ETH",
            "quoteUnit": "USDT",
            "price": "3996.7",
            "priceChange": "-23.32",
            "upOrDown": "DOWN",
            "fluctuating": "-0.5832311657117222",
            "tradingVolume": "139024.583546",
            "star": false,
            "starred": false,
            "lineGraphProps": {
                "dataArray": [
                    3991.5,
                    3991.6
                ]
            }
        }
    ]
}
```

#### 失敗的回傳
> `limit`, `begin`, `end` 輸入數字以外的type會有以下錯誤提示
```
/api/v1/market/tickers?begin=aaa&limit=aaa&end=aaa
```

```json
{
    "statusCode": 400,
    "message": [
        "begin must be a number conforming to the specified constraints",
        "end must be a number conforming to the specified constraints",
        "limit must be a number conforming to the specified constraints"
    ],
    "error": "Bad Request"
}
```

>`timestamp`沒有使用開放的間距會提供特殊錯誤提示
```
/api/v1/market/tickers?timeSpan=1ma
```

```json
{
    "statusCode": 400,
    "message": [
        "timeSpan must be one of the following values: 1s, 15s, 30s, 1m, 3m, 5m, 15m, 30m, 1h, 4h, 12h, 1d"
    ],
    "error": "Bad Request"
}
```


# listDepositCryptocurrencies
 - description: depositable currencies provided by TideBit-DeFi
## Request
### Request url
```typescript=
GET /api/v1/market/deposit-currencies
```

### Request Example
list Deposit Cryptocurrencies
```typescript=
GET /api/v1/market/deposit-currencies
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
GET /api/v1/market/withdraw-currencies
```
### Request Example
list Withdraw Cryptocurrencies
```typescript=
GET /api/v1/market/withdraw-currencies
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

# listCandlesticks
 - description: Retrieve the candlestick chart data of a ticker. Charts are returned in groups based on the requested bar.
## Request
### Request url
```typescript
GET /api/v1/candlesticks/:instId
```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| symbol    | string  | ticker id || instId  | true     | null |
| timespan  | string  | current support timespan: 5m/15m/30m/1H/4H/12H/1D | true | null |
| limit     | integer | maximum length of candlestick data. maximum: 300, minimum: 0 | false | 300 |

### Request Example
get Candlestick Data
```typescript
GET /api/v1/candlesticks/ETH-USDT?timeSpan=1d
```
## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | (ICandlestick \| null| response data |

### Response Example
- 成功的回傳
```json
{
    "code": "00000000",
    "success": true,
    "data": {
        "instId": "ETH-USDT",
        "candlesticks": [
            {
                "x": "2023-04-07T10:05:00.000Z",
                "y": {
                    "open": 1855.35,
                    "high": 1880.18,
                    "low": 0,
                    "close": 1870.44,
                    "volume": 56074.10007700016,
                    "value": 104575982.48994844
                }
            },
            {
                "x": "2023-04-08T10:05:00.000Z",
                "y": {
                    "open": 0,
                    "high": 1871.54,
                    "low": 0,
                    "close": 1836.51,
                    "volume": 64863.01099600003,
                    "value": 119659869.81917264
                }
            },
            ...,
            {
                "x": "2023-07-06T10:05:00.000Z",
                "y": {
                    "open": 1941.22,
                    "high": 1944.8,
                    "low": 1825.2,
                    "close": 1858.79,
                    "volume": 114528.65478099999,
                    "value": 214828559.64721274
                }
            }
        ]
    }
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
GET /api/v1/market/quotation
```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| symbol    | string  | ticker id   | true     | ETH |

### Request Example

```typescript
GET /api/v1/market/quotation?symbol=ETH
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
GET /api/v1/market/tickerhistory
```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| symbol    | string  | ticker id   | true     | ETH |
| timespan  | string  | current support timespan: 1m/3m/5m/15m/30m/1H/4H/12H/1D | false | 1m |
| limit     | integer | maximum length of candlestick data. maximum: 50, minimum: 0. | false | 50 |

### Request Example

```typescript
GET /api/v1/market/tickerhistory?symbol=ETH&timespan=1m&limit=50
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
GET /api/v1/market/stopfeepercentage
```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |

### Request Example

```typescript
GET /api/v1/market/stopfeepercentage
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