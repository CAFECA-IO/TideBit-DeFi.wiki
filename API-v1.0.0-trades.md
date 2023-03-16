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


