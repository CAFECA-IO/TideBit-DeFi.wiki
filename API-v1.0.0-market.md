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
