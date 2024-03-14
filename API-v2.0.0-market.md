# listTickers
 - description: available tickers provide by TideBit-DeFi, all tickers' base unit is USDT
 
## Request
### Request url
```typescript
GET /api/v2/market/tickers
```
### Parameters
| name      |   type    | description | required | default |
| --------  | --------- | ----------- | -------- | ------- |
| instId    |   string  | If an instId is provided in the query, the system will return ticker data for that specific instId. If no instId is specified, ticker data for all instIds will be returned. | false | undefined |
| begin     | timestamp | API will return tickers which was after this timestamp | false | 0 (1970/1/1 0:0:0) |
| end.      | timestamp | API will return tickers which was before this timestamp | false | Infinity |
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
