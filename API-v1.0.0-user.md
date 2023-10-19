# listHistories
 - descriptions: retrive user order records, including order modification records, for example: cfd order can be create, update and close.
## Request
### Request url
```typescript
GET /api/v1/bolt-transactions/history
```
### Headers
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| Dewt      | string  | Decentralized Web Token（DeWT) 是我們專為 TideBit-DeFi 設計的去中心化認證機制，為用戶登入時簽名的內容加上用戶簽名的結果進行 rlp 編碼  | true    | --      |

### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| ordertype | string  | TideBit-DeFi currently support 3 types of order: 'CFD', 'DEPOSIT', 'WITHDRAW' | false | null |
| limit     | integer | maximum records of user histories | false | 100 |

### Request Example
list User Histories
```typescript
GET /api/v1/bolt-transactions/history
Headers:
    DeWT: <DeWT>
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
 - descriptions: add user's favorite tickers, and store as array of string
## Request
### Request url
```typescript
PUT /api/user/tickers
```
### Headers
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| Dewt      | string  | Decentralized Web Token（DeWT) 是我們專為 TideBit-DeFi 設計的去中心化認證機制，為用戶登入時簽名的內容加上用戶簽名的結果進行 rlp 編碼  | true    | --      |

### body
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| ticker    | string  | ticker id   | true     | -       |
| starred   | boolean | if true add favorite, else remove favorite | true      | true       |

### Request Example
```typescript
PUT /api/user/tickers

const body = {
    ticker: 'ETH',
    starred: true
}

Headers:
    DeWT: <DeWT>
```
## Response
### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | string[]      | response data |

### Response Example
- 成功的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": "User favorite tickers",
    "payload": ["ETH"]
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

# removeFavoriteTickers
 - descriptions: remove user's favorite tickers from array of string
## Request
### Request url
```typescript
PUT /api/user/tickers
```
### Headers
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| Dewt      | string  | Decentralized Web Token（DeWT) 是我們專為 TideBit-DeFi 設計的去中心化認證機制，為用戶登入時簽名的內容加上用戶簽名的結果進行 rlp 編碼  | true    | --      |
### body
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| ticker    | string  | ticker id   | true     | -       |
| starred   | boolean | if true add favorite, else remove favorite | true      | false       |

### Request Example
```typescript
PUT /api/user/tickers

const body = {
    ticker: 'ETH',
    starred: false
}

Headers:
    DeWT: <DeWT>
```
## Response
### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | string[]      | response data |

### Response Example
- 成功的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": "User favorite tickers",
    "payload": [],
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
# listFavoriteTickers
 - descriptions: get user's favorite tickers
## Request
### Request url
```typescript
GET /api/user/tickers
```
### Headers
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| Dewt      | string  | Decentralized Web Token（DeWT) 是我們專為 TideBit-DeFi 設計的去中心化認證機制，為用戶登入時簽名的內容加上用戶簽名的結果進行 rlp 編碼  | true    | --      |

### Request Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |

### Request Example
```typescript
GET /api/user/tickers

Headers:
    DeWT: <DeWT>
```
## Response
### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | string[]      | response data |

### Response Example
- 成功的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": "User favorite tickers",
    "payload": ["ETH"]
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

# listBalances
 - descriptions: list user balances in TideBit-DeFi
## Request
### Request url
```typescript
GET /api/v1/balances
```
### Headers
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| Dewt      | string  | Decentralized Web Token（DeWT) 是我們專為 TideBit-DeFi 設計的去中心化認證機制，為用戶登入時簽名的內容加上用戶簽名的結果進行 rlp 編碼  | true    | --      |

### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |

### Request Example
```typescript
GET /api/v1/balances
Headers:
    DeWT: <DeWT>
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
    "message": "user balances",
    "payload": [
        {
            currency: "ETH",
            available: 71.92,
            locked: 12.1;
        },
        {
            currency: "BTC",
            available: 1.92,
            locked: 0;
        },
        {
            currency: "USDT",
            available: 138.23,
            locked: 80.44;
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
    "message": "bad input parameter",
    "payload": null
}
```

# sendEmailCode
- description: verify user email send code to user
## Request
### Request url
```typescript
POST /api/v1/user/code
```
### body
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| email     | string  | user email  | true     | -       |
| hashcash  | string  | 8-digit-code  | true     | -       |

### Request Example
```typescript
POST /api/v1/user/code

const body = {
    email: "emily.liang@mermer.cc",
    code: "10821569"
}
```

## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | boolean \| null| response data, if is true, send code to email successfully, otherwise fail to send code to user email |

### Response Example
- 成功的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": "result of send verify email code",
    "payload": ture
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
# connectEmail
- description: connet user's wallet with user's email in TideBit-DeFi system
## Request
### Request url
```typescript
POST /api/v1/user/email
```
### body
| name      | type    | description  | required | default |
| --------  | ------- | ------------ | -------- | ------- |
| email     | string  | user email   | true     | -       |
| code      | string  | 8-digit code | true     | -       |

### Request Example
```typescript
POST /api/v1/user/email

const body = {
    email: "emily.liang@mermer.cc",
    code: "36521478"
}
```
## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | boolean \| null| response data, result of connect wallet with email |

### Response Example
- 成功的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": "result of connect wallet with email",
    "payload": true,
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
# connectTideBit
- description: connet user's wallet with user's tideBitAccount in TideBit-DeFi system
## Request
### Request url
```typescript
POST /api/v1/user/tidebit
```
### body
| name      | type    | description  | required | default |
| --------  | ------- | ------------ | -------- | ------- |
| username     | string  | user email   | true     | -       |
| passhash     | string  | hash | true     | -       |
| salt      | string  | string | true     | -       |

### Request Example
```typescript
POST /api/v1/user/tidebit

const body = {
    username: "emily.liang@mermer.cc",
    passhash: "0x"
    passhash: "36521478",
}
```
## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | boolean \| null| response data, result of connect wallet with tidebit |

### Response Example
- 成功的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": "result of connect wallet with email",
    "payload": true,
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
# updateUserIcon
- description: update user's icon in TideBit-DeFi system
## Request
### Request url
```typescript
POST /api/v1/user/icon
```
### body
| name      | type    | description  | required | default |
| --------  | ------- | ------------ | -------- | ------- |
| icon     | string  | user icon   | true     | -       |
| passhash     | string  | hash | true     | -       |
| salt      | string  | string | true     | -       |

### Request Example
```typescript
POST /api/v1/user/icon

const body = {
    icon: "",
    passhash: "0x"
    passhash: "36521478",
}
```
## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | boolean \| null| response data, result of update user Icon |

### Response Example
- 成功的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": "result of connect wallet with email",
    "payload": true,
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
# listSubscribeStatus
- description: list subscribe status, both email notifications and news letters
### Request url
```typescript
GET /api/v1/user/subscrible
```
### Request Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |

### Request Example
```typescript
GET /api/v1/user/subscrible

```
## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | ISubscribeData[] \| null| response data |

### Response Example
- 成功的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": "result of user's subscrible",
    "payload": [
        {
            type: "EMAIL_NOTIFICATIONS",
            subscribe: false
        },
        {
            type: "NEWS_LETTERS",
            subscribe: false
        }
    ],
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

# subscribeEmailNotifications
- description: subscribe email notifications or unsubcrible
## Request
### Request url
```typescript
PUT /api/v1/user/subscrible
```
### body
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| type      | string  | can be EMAIL_NOTIFICATIONS or NEWS_LETTERS | true | EMAIL_NOTIFICATIONS |
| subscrible      | boolean  | true is subscribe, false is unsubcribe | true | true |


### Request Example
```typescript
PUT /api/user/subscrible

const body = {
    type: "EMAIL_NOTIFICATIONS",
    subcribe: true
}
```
## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | ISubscribeData[] \| null| response data |

### Response Example
- 成功的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": 'result of updating email notifications subscribled status',
    "payload": [
        {
            type: "EMAIL_NOTIFICATIONS",
            subscribe: true
        },
        {
            type: "NEWS_LETTERS",
            subscribe: false
        }
    ],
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
# subscribeNewsletters
- description: subscribe news letters or unsubcrible
### Request url
```typescript
PUT /api/v1/user/subscrible
```
### body
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| type      | string  | can be EMAIL_NOTIFICATIONS or NEWS_LETTERS | true | NEWS_LETTERS |
| subscrible      | boolean  | true is subscribe, false is unsubcribe | true | true |


### Request Example
```typescript
PUT /api/v1/user/subscrible

const body = {
    type: "NEWS_LETTERS",
    subcribe: true
}
```
## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | ISubscribeData[] \| null| response data |

### Response Example
- 成功的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": "result of updating news letters subscribled status",
    "payload": [
        {
            type: "EMAIL_NOTIFICATIONS",
            subscribe: true
        },
        {
            type: "NEWS_LETTERS",
            subscribe: true
        }
    ],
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

# listReadNotifications
- description: list user read notifications
## Request
### Request url
```typescript
GET /api/v1/user/notifications
```
### Request Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |

### Request Example
```typescript!
GET /api/v1/user/notifications
```
## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | string[] \| null| response data, return list of notificationId that user has read  |

### Response Example
- 成功的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": "list of notificationId that user has read",
    "payload": ["N20230316_001"],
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

# readNotification
- description: add user read notification
## Request
### Request url
```typescript
POST /api/v1/user/notifications
```
### body
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| notificationIds  | string[] | array of notification id | true | - |


### Request Example
```typescript!
POST /api/user/notifications

const body = {
    notificationId: [
        "N20230316_001"
    ]
}
```
## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | string[] \| null| response data, return list of notificationId that user has read  |

### Response Example
- 成功的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": "list of notificationId that user has read",
    "payload": ["N20230316_001"],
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
# getPNL
- description: get user PNL
## Request
### Request url
```typescript
GET /api/v1/user/pnl
```
### Request
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| begin  | number | timespan | no | TideBit-DeFi create time |
| end  | number | timespan | no |now |

### Request Example
```typescript!
GET /api/v1/user/pnl

```
## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | IPnl \| null| response data, return IPnl  |

### Response Example
- 成功的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": "list of notificationId that user has read",
    "payload": {
       type: ProfitState.PROFIT,
       value: 100,
    },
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
