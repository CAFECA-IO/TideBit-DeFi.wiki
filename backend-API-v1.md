# tag:
- name: users
  - description: Secured login-user-only calls
- name: market
  - description: public market data
## API settings
- openapi: 3.0.0
- info:
  - title: TideBit-DeFi API
  - description: This is a simple API
  - contact:
    - email: emily.liang@mermer.cc
  - license:
    - name: Apache 2.0
    - url: http://www.apache.org/licenses/LICENSE-2.0.html
  - version: 1.0.0
- servers:
- url: https://virtserver.swaggerhub.com/TzuHanLiang/TideBit-DeFi/1.0.0
- description: SwaggerHub API Auto Mocking
- edit: https://app.swaggerhub.com/apis/TzuHanLiang/TideBit-DeFi/1.0.0
## 統一的Response格式
```json
{
  "powerby": "TideBit-DeFi API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "Human-readable medium",
  "payload": {}
}
```
## listTickers
### tag
- market
### HTTP Request
```json
GET /api/tickers
```
### parameters:
#### limit
- name: limit
- in: query
- description: maximum number of ticker linegraph data array length
- required: true
- style: form
- explode: true
- schema:
  - maximum: 50
  - minimum: 0
  - type: integer
  - format: int32
  - default: 50
#### timespan
- name: timespan
- in: query
- description: timespan of ticker linegraph data array
- required: true
- style: form
- explode: true
- schema:
  - type: string
  - format: string
  - default: 1m
- example: 1m/3m/5m/15m/30m/1H/4H/12H/1D

### Request Example
list available tickers
```
GET /api/tickers?limit=50&timespan=1m
```
### Response
- responses:
  - "200":
    - powerby : "TideBit-DeFi api 1.0.0",
    - success: true
    - code: 00000000
    - message: list available tickers
    - payload:
      - application/json:
        - schema:
          - type: array
          - items:
            - $ref: '#/components/schemas/TickerData'
  - "400":
    - powerby : "TideBit-DeFi api 1.0.0",
    - success: false
    - code: 09000000
    - message: bad input parameter
    - payload: 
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
    "payload": {}
}
```

## getCandlestickData
### tag
- market
### HTTP Request
```json
GET /api/candlesticks/[ticker]
```
### parameters:
#### limit
- name: limit
- in: query
- description: maximum number of ticker linegraph data array length
- required: true
- style: form
- explode: true
- schema:
  - maximum: 50
  - minimum: 0
  - type: integer
  - format: int32
  - default: 50
#### timespan
- name: timespan
- in: query
- description: timespan of ticker linegraph data array
- required: true
- style: form
- explode: true
- schema:
  - type: string
  - format: string
  - default: 1m
- example: 1m/3m/5m/15m/30m/1H/4H/12H/1D

### Request Example
get Candlestick Data
```
GET /api/candlesticks/eth?limit=50&timespan=1m
```
### Response
- responses:
  - "200":
    - powerby : "TideBit-DeFi api 1.0.0",
    - success: true
    - code: 00000000
    - message: candlestick data
    - payload:
      - application/json:
        - schema:
          - type: array
          - items:
            - $ref: '#/components/schemas/CandlestickData'
  - "400":
    - powerby : "TideBit-DeFi api 1.0.0",
    - success: false
    - code: 09000000
    - message: bad input parameter
    - payload: 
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
    "payload": {}
}
```

## listDepositCryptocurrencies
### tag
- market
### HTTP Request
```json
GET /api/deposits-currency
```

### Request Example
list Deposit Cryptocurrencies
```
GET /api/deposits-currency
```
### Response
- responses:
  - "200":
    - powerby : "TideBit-DeFi api 1.0.0",
    - success: true
    - code: 00000000
    - message: deposit cryptocurrencies
    - payload:
      - application/json:
        - schema:
          - type: array
          - items:
            - $ref: '#/components/schemas/Cryptocurrency'
  - "400":
    - powerby : "TideBit-DeFi api 1.0.0",
    - success: false
    - code: 01000000
    - message: internal server error
    - payload: 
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
    "payload": {}
}
```

## listWithdrawCryptocurrencies
### tag
- market
### HTTP Request
```json
GET /api/withdraws-currency
```

### Request Example
list Withdraw Cryptocurrencies
```
GET /api/withdraws-currency
```
### Response
- responses:
  - "200":
    - powerby : "TideBit-DeFi api 1.0.0",
    - success: true
    - code: 00000000
    - message: withdraw cryptocurrencies
    - payload:
      - application/json:
        - schema:
          - type: array
          - items:
            - $ref: '#/components/schemas/Cryptocurrency'
  - "400":
    - powerby : "TideBit-DeFi api 1.0.0",
    - success: false
    - code: 01000000
    - message: internal server error
    - payload: 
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
    "payload": {}
}
```

## listUserDespositHistories
### tag
- users
### HTTP Request
```json
GET /api/deposit
```
### Parameters
#### limit
- name: limit
- in: query
- description: maximum number of ticker linegraph data array length
- required: true
- style: form
- explode: true
- schema:
  - maximum: 50
  - minimum: 0
  - type: integer
  - format: int32
  - default: 50
### Request Example
list User Desposit Histories
```
GET /api/deposit?limit=100
```
### Response
- responses:
  - "200":
    - powerby : "TideBit-DeFi api 1.0.0",
    - success: true
    - code: 00000000
    - message: list User Desposit Histories
    - payload:
      - application/json:
        - schema:
          - type: array
          - items:
            - $ref: '#/components/schemas/AcceptedDepositOrder'
  - "400":
    - powerby : "TideBit-DeFi api 1.0.0",
    - success: false
    - code: 01000000
    - message: internal server error
    - payload: 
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
    "payload": {}
}
```
## users
### /cfds
#### get
```
      summary: users cfds history
      description: |
        By passing in the appropriate options, you can search for
        users fds history in the system
      operationId: cfds
      parameters:
      - name: limit
        in: query
        description: maximum number of cfd records
        required: true
        style: form
        explode: true
        schema:
          maximum: 50
          minimum: 0
          type: integer
          format: int32
          default: 50
      responses:
        "200":
          description: list users cfds history
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/AcceptedCFDOrder'
        "400":
          description: bad input parameter
```  
#### post  
```
      summary: adds an cfd item
      description: Adds an cfd order to the system
      operationId: addCFDOrder
      requestBody:
        description: cfd order to add
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/AcceptedCFDOrder'
      responses:
        "201":
          description: cfd order created
        "400":
          description: invalid input, object invalid
        "409":
          description: an existing cfd order already exists
```
### /deposits
#### get
```
      summary: users deposit history
      description: |
        By passing in the appropriate options, you can search for
        users fds history in the system
      operationId: deposit
      parameters:
      - name: limit
        in: query
        description: maximum number of deposit records
        required: true
        style: form
        explode: true
        schema:
          maximum: 50
          minimum: 0
          type: integer
          format: int32
          default: 50
      responses:
        "200":
          description: list users deposit history
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/AcceptedDepositOrder'
        "400":
          description: bad input parameter
```
#### post
```
      summary: adds a deposit order
      description: Adds an deposit order to the system
      operationId: addDepositOrder
      requestBody:
        description: deposit order to add
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/AcceptedDepositOrder'
      responses:
        "201":
          description: item created
        "400":
          description: invalid input, object invalid
        "409":
          description: an existing deposit order already exists
```
### /withdraws
#### get
```
      summary: users withdraw history
      description: |
        By passing in the appropriate options, you can search for
        users fds history in the system
      operationId: withdraws
      parameters:
      - name: limit
        in: query
        description: maximum number of withdraw records
        required: true
        style: form
        explode: true
        schema:
          maximum: 50
          minimum: 0
          type: integer
          format: int32
          default: 50
      responses:
        "200":
          description: list users withdraw history
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/AcceptedWithdrawOrder'
        "400":
          description: bad input parameter
```
#### post
```
      summary: adds an withdraw order
      description: Adds an withdraw order to the system
      operationId: addWithdrawOrder
      requestBody:
        description: withdraw order to add
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/AcceptedWithdrawOrder'
      responses:
        "201":
          description: item created
        "400":
          description: invalid input, object invalid
        "409":
          description: an existing withdraw order already exists
```
# components:
## schemas:
### TickerData:
      required:
      - chain
      - currency
      - fluctuating
      - lineGraphProps
      - price
      - priceChange
      - star
      - starred
      - tokenImg
      - tradingVolume
      - upOrDown
      type: object
      properties:
        currency:
          type: string
          example: ETH
        chain:
          type: string
          format: hex string
          example: "1"
        star:
          type: boolean
          example: false
        starred:
          type: boolean
          example: false
        price:
          type: number
          example: 1620.74
        priceChange:
          type: number
          example: 71.52
        fluctuating:
          type: number
          example: 4.46
        tradingVolume:
          type: number
          example: 281819.863048
        tokenImg:
          type: string
          example: /elements/group_2371.svg
        upOrDown:
          type: array
          example: UP
          items:
            type: string
            enum:
            - UP
            - DOWN
        lineGraphProps:
          $ref: '#/components/schemas/LineGraphProps'
### LineGraphProps:
      type: object
      properties:
        dataArray:
          type: array
          example:
          - 1620.74
          - 1620.67
          - 1544.09
          - 1589.73
          - 1575.12
          - 1578.42
          - 1611.41
          - 1584.61
          - 1588.98
          - 1575.46
          items:
            type: number
        strokeColor:
          type: array
          example:
          - '#17BF88'
          - '#E86D6D'
          - '#E86D6D'
          - '#17BF88'
          - '#E86D6D'
          - '#17BF88'
          - '#17BF88'
          - '#E86D6D'
          - '#17BF88'
          - '#E86D6D'
          items:
            type: string
        lineGraphWidth:
          type: string
          example: "170"
        lineGraphWidthMobile:
          type: string
          example: "140"
### Cryptocurrency:
      required:
      - contract
      - decimals
      - fee
      - icon
      - id
      - name
      - symbol
      properties:
        id:
          type: string
          example: ETH
        symbol:
          type: string
          example: ETH
        name:
          type: string
          example: Ethereum
        icon:
          type: string
          example: /elements/group_2371.svg
        decimals:
          type: number
          example: 18
        contract:
          type: string
          format: hex string
          example: 0x
        fee:
          type: number
          example: 0
### Margin:
      required:
      - asset
      - number
      type: object
      properties:
        asset:
          type: string
          example: ETH
        amount:
          type: number
          example: 1539.89
### AcceptedDepositOrder:
      required:
      - decimals
      - fee
      - targetAmount
      - targetAsset
      - to
      type: object
      properties:
        targetAsset:
          type: string
          example: ETH
        targetAmount:
          type: number
          example: 1
        decimals:
          type: number
          example: 18
        to:
          type: string
          format: hex string
          example: 0x
        remark:
          type: string
          example: ""
        fee:
          type: number
          example: 0
### AcceptedWithdrawOrder:
      required:
      - fee
      - targetAmount
      - targetAsset
      - to
      type: object
      properties:
        targetAsset:
          type: string
          example: ETH
        targetAmount:
          type: number
          example: 1
        to:
          type: string
          format: hex string
          example: 0x
        remark:
          type: string
          example: ""
        fee:
          type: number
          example: 0
### AcceptedCFDOrder:
      required:
      - amount
      - closePrice
      - createTimestamp
      - fee
      - guaranteedStop
      - guaranteedStopFee
      - leverage
      - liquidationPrice
      - liquidationTime
      - margin
      - openPrice
      - state
      - targetAsset
      - ticker
      - typeOfPosition
      - uniAsset
      type: object
      properties:
        ticker:
          type: string
          example: ETH
        state:
          type: array
          example: OPENING
          items:
            type: string
            enum:
            - OPENING
            - CLOSED
            - FREEZED
        typeOfPosition:
          type: array
          example: BUY
          items:
            type: string
            enum:
            - BUY
            - SELL
        targetAsset:
          type: string
          example: ETH
        uniAsset:
          type: string
          example: USDT
        openPrice:
          type: number
          example: 1603.2
        amount:
          type: number
          example: 1.5
        leverage:
          type: number
          example: 5
        margin:
          $ref: '#/components/schemas/Margin'
        takeProfit:
          type: number
          example: 100
        stopLoss:
          type: number
          example: 100
        fee:
          type: number
          example: 0.23
        guaranteedStop:
          type: boolean
          example: true
        guaranteedStopFee:
          type: number
          example: 0.71
        liquidationPrice:
          type: number
          example: 1702
        liquidationTime:
          type: number
          example: 1678870302
        createTimestamp:
          type: integer
          example: 1678783902
        closePrice:
          type: number
          example: 1501
        closeTimestamp:
          type: number
          example: 1678870302
        closedType:
          type: array
          example: SCHEDULEÏ
          items:
            type: string
            enum:
            - SCHEDULE
            - FORCED_LIQUIDATION
            - STOP_LOSS
            - TAKE_PROFIT
            - BY_USER
        forcedClose:
          type: boolean
          example: true
        remark:
          type: string
          example: ""
### CandlestickData:
      required:
      - x
      - "y"
      type: object
      properties:
        x:
          type: string
          format: date
        y:
          type: array
          example:
          - 1620.74
          - 1620.67
          - 1544.09
          - 1589.73
          items:
            type: number
---

```json=
{
  "openapi": "3.0.0",
  "info": {
    "title": "Simple Inventory API",
    "description": "This is a simple API",
    "contact": {
      "email": "emily.liang@mermer.cc"
    },
    "license": {
      "name": "Apache 2.0",
      "url": "http://www.apache.org/licenses/LICENSE-2.0.html"
    },
    "version": "1.0.0"
  },
  "servers": [
    {
      "url": "https://virtserver.swaggerhub.com/TzuHanLiang/TideBit-DeFi/1.0.0",
      "description": "SwaggerHub API Auto Mocking"
    }
  ],
  "tags": [
    {
      "name": "users",
      "description": "Secured login-user-only calls"
    },
    {
      "name": "market",
      "description": "public market data"
    }
  ],
  "paths": {
    "/tickers": {
      "get": {
        "tags": [
          "market"
        ],
        "summary": "available tickers",
        "description": "By passing in the appropriate options, you can search for\navailable tickers in the system\n",
        "operationId": "tickers",
        "parameters": [
          {
            "name": "limit",
            "in": "query",
            "description": "maximum number of ticker linegraph data array length",
            "required": true,
            "style": "form",
            "explode": true,
            "schema": {
              "maximum": 50,
              "minimum": 0,
              "type": "integer",
              "format": "int32",
              "default": 50
            }
          },
          {
            "name": "timespan",
            "in": "query",
            "description": "timespan of ticker linegraph data array",
            "required": true,
            "style": "form",
            "explode": true,
            "schema": {
              "type": "string",
              "format": "string",
              "default": "1m"
            },
            "example": "1m/3m/5m/15m/30m/1H/4H/12H/1D"
          }
        ],
        "responses": {
          "200": {
            "description": "list available tickers",
            "content": {
              "application/json": {
                "schema": {
                  "type": "array",
                  "items": {
                    "$ref": "#/components/schemas/TickerData"
                  }
                }
              }
            }
          },
          "400": {
            "description": "bad input parameter"
          }
        }
      }
    },
    "/candlesticks": {
      "get": {
        "tags": [
          "market"
        ],
        "summary": "ticker's candlestick data",
        "description": "By passing in the appropriate options, you can search for\navailable ticker's candlestick data in the system\n",
        "operationId": "candlestickData",
        "parameters": [
          {
            "name": "limit",
            "in": "query",
            "description": "maximum length of candlestick data",
            "required": true,
            "style": "form",
            "explode": true,
            "schema": {
              "maximum": 50,
              "minimum": 0,
              "type": "integer",
              "format": "int32",
              "default": 50
            }
          },
          {
            "name": "timespan",
            "in": "query",
            "description": "timespan of candlestick data",
            "required": true,
            "style": "form",
            "explode": true,
            "schema": {
              "type": "string",
              "format": "string",
              "default": "1m"
            },
            "example": "1m/3m/5m/15m/30m/1H/4H/12H/1D"
          }
        ],
        "responses": {
          "200": {
            "description": "list ticker's candlestick data",
            "content": {
              "application/json": {
                "schema": {
                  "type": "array",
                  "items": {
                    "$ref": "#/components/schemas/CandlestickData"
                  }
                }
              }
            }
          },
          "400": {
            "description": "bad input parameter"
          }
        }
      }
    },
    "/deposits-currency": {
      "get": {
        "tags": [
          "market"
        ],
        "summary": "available deposits currency",
        "description": "By passing in the appropriate options, you can search for\navailable deposits currency in the system\n",
        "operationId": "depositCurrency",
        "parameters": [
          {
            "name": "limit",
            "in": "query",
            "description": "maximum number of currency",
            "required": true,
            "style": "form",
            "explode": true,
            "schema": {
              "maximum": 50,
              "minimum": 0,
              "type": "integer",
              "format": "int32",
              "default": 50
            }
          }
        ],
        "responses": {
          "200": {
            "description": "list available deposits currency",
            "content": {
              "application/json": {
                "schema": {
                  "type": "array",
                  "items": {
                    "$ref": "#/components/schemas/Cryptocurrency"
                  }
                }
              }
            }
          },
          "400": {
            "description": "bad input parameter"
          }
        }
      }
    },
    "/withdraws-currency": {
      "get": {
        "tags": [
          "market"
        ],
        "summary": "available withdraws currency",
        "description": "By passing in the appropriate options, you can search for\navailable deposits currency in the system\n",
        "operationId": "withdrawCurrency",
        "parameters": [
          {
            "name": "limit",
            "in": "query",
            "description": "maximum number of currency",
            "required": true,
            "style": "form",
            "explode": true,
            "schema": {
              "maximum": 50,
              "minimum": 0,
              "type": "integer",
              "format": "int32",
              "default": 50
            }
          }
        ],
        "responses": {
          "200": {
            "description": "list available withdraws currency",
            "content": {
              "application/json": {
                "schema": {
                  "type": "array",
                  "items": {
                    "$ref": "#/components/schemas/Cryptocurrency"
                  }
                }
              }
            }
          },
          "400": {
            "description": "bad input parameter"
          }
        }
      }
    },
    "/cfds": {
      "get": {
        "tags": [
          "users"
        ],
        "summary": "users cfds history",
        "description": "By passing in the appropriate options, you can search for\nusers fds history in the system\n",
        "operationId": "cfds",
        "parameters": [
          {
            "name": "limit",
            "in": "query",
            "description": "maximum number of cfd records",
            "required": true,
            "style": "form",
            "explode": true,
            "schema": {
              "maximum": 50,
              "minimum": 0,
              "type": "integer",
              "format": "int32",
              "default": 50
            }
          }
        ],
        "responses": {
          "200": {
            "description": "list users cfds history",
            "content": {
              "application/json": {
                "schema": {
                  "type": "array",
                  "items": {
                    "$ref": "#/components/schemas/AcceptedCFDOrder"
                  }
                }
              }
            }
          },
          "400": {
            "description": "bad input parameter"
          }
        }
      },
      "post": {
        "tags": [
          "users"
        ],
        "summary": "adds an cfd item",
        "description": "Adds an cfd order to the system",
        "operationId": "addCFDOrder",
        "requestBody": {
          "description": "cfd order to add",
          "content": {
            "application/json": {
              "schema": {
                "$ref": "#/components/schemas/AcceptedCFDOrder"
              }
            }
          }
        },
        "responses": {
          "201": {
            "description": "cfd order created"
          },
          "400": {
            "description": "invalid input, object invalid"
          },
          "409": {
            "description": "an existing cfd order already exists"
          }
        }
      }
    },
    "/deposits": {
      "get": {
        "tags": [
          "users"
        ],
        "summary": "users deposit history",
        "description": "By passing in the appropriate options, you can search for\nusers fds history in the system\n",
        "operationId": "deposit",
        "parameters": [
          {
            "name": "limit",
            "in": "query",
            "description": "maximum number of deposit records",
            "required": true,
            "style": "form",
            "explode": true,
            "schema": {
              "maximum": 50,
              "minimum": 0,
              "type": "integer",
              "format": "int32",
              "default": 50
            }
          }
        ],
        "responses": {
          "200": {
            "description": "list users deposit history",
            "content": {
              "application/json": {
                "schema": {
                  "type": "array",
                  "items": {
                    "$ref": "#/components/schemas/AcceptedDepositOrder"
                  }
                }
              }
            }
          },
          "400": {
            "description": "bad input parameter"
          }
        }
      },
      "post": {
        "tags": [
          "users"
        ],
        "summary": "adds a deposit order",
        "description": "Adds an deposit order to the system",
        "operationId": "addDepositOrder",
        "requestBody": {
          "description": "deposit order to add",
          "content": {
            "application/json": {
              "schema": {
                "$ref": "#/components/schemas/AcceptedDepositOrder"
              }
            }
          }
        },
        "responses": {
          "201": {
            "description": "item created"
          },
          "400": {
            "description": "invalid input, object invalid"
          },
          "409": {
            "description": "an existing deposit order already exists"
          }
        }
      }
    },
    "/withdraws": {
      "get": {
        "tags": [
          "users"
        ],
        "summary": "users withdraw history",
        "description": "By passing in the appropriate options, you can search for\nusers fds history in the system\n",
        "operationId": "withdraws",
        "parameters": [
          {
            "name": "limit",
            "in": "query",
            "description": "maximum number of withdraw records",
            "required": true,
            "style": "form",
            "explode": true,
            "schema": {
              "maximum": 50,
              "minimum": 0,
              "type": "integer",
              "format": "int32",
              "default": 50
            }
          }
        ],
        "responses": {
          "200": {
            "description": "list users withdraw history",
            "content": {
              "application/json": {
                "schema": {
                  "type": "array",
                  "items": {
                    "$ref": "#/components/schemas/AcceptedWithdrawOrder"
                  }
                }
              }
            }
          },
          "400": {
            "description": "bad input parameter"
          }
        }
      },
      "post": {
        "tags": [
          "users"
        ],
        "summary": "adds an withdraw order",
        "description": "Adds an withdraw order to the system",
        "operationId": "addWithdrawOrder",
        "requestBody": {
          "description": "withdraw order to add",
          "content": {
            "application/json": {
              "schema": {
                "$ref": "#/components/schemas/AcceptedWithdrawOrder"
              }
            }
          }
        },
        "responses": {
          "201": {
            "description": "item created"
          },
          "400": {
            "description": "invalid input, object invalid"
          },
          "409": {
            "description": "an existing withdraw order already exists"
          }
        }
      }
    }
  },
  "components": {
    "schemas": {
      "TickerData": {
        "required": [
          "chain",
          "currency",
          "fluctuating",
          "lineGraphProps",
          "price",
          "priceChange",
          "star",
          "starred",
          "tokenImg",
          "tradingVolume",
          "upOrDown"
        ],
        "type": "object",
        "properties": {
          "currency": {
            "type": "string",
            "example": "ETH"
          },
          "chain": {
            "type": "string",
            "format": "hex string",
            "example": "1"
          },
          "star": {
            "type": "boolean",
            "example": false
          },
          "starred": {
            "type": "boolean",
            "example": false
          },
          "price": {
            "type": "number",
            "example": 1620.74
          },
          "priceChange": {
            "type": "number",
            "example": 71.52
          },
          "fluctuating": {
            "type": "number",
            "example": 4.46
          },
          "tradingVolume": {
            "type": "number",
            "example": 281819.863048
          },
          "tokenImg": {
            "type": "string",
            "example": "/elements/group_2371.svg"
          },
          "upOrDown": {
            "type": "array",
            "example": "UP",
            "items": {
              "type": "string",
              "enum": [
                "UP",
                "DOWN"
              ]
            }
          },
          "lineGraphProps": {
            "$ref": "#/components/schemas/LineGraphProps"
          }
        }
      },
      "LineGraphProps": {
        "type": "object",
        "properties": {
          "dataArray": {
            "type": "array",
            "example": [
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
            "items": {
              "type": "number"
            }
          },
          "strokeColor": {
            "type": "array",
            "example": [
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
            "items": {
              "type": "string"
            }
          },
          "lineGraphWidth": {
            "type": "string",
            "example": "170"
          },
          "lineGraphWidthMobile": {
            "type": "string",
            "example": "140"
          }
        }
      },
      "Cryptocurrency": {
        "required": [
          "contract",
          "decimals",
          "fee",
          "icon",
          "id",
          "name",
          "symbol"
        ],
        "properties": {
          "id": {
            "type": "string",
            "example": "ETH"
          },
          "symbol": {
            "type": "string",
            "example": "ETH"
          },
          "name": {
            "type": "string",
            "example": "Ethereum"
          },
          "icon": {
            "type": "string",
            "example": "/elements/group_2371.svg"
          },
          "decimals": {
            "type": "number",
            "example": 18
          },
          "contract": {
            "type": "string",
            "format": "hex string",
            "example": "0x"
          },
          "fee": {
            "type": "number",
            "example": 0
          }
        }
      },
      "Margin": {
        "required": [
          "asset",
          "number"
        ],
        "type": "object",
        "properties": {
          "asset": {
            "type": "string",
            "example": "ETH"
          },
          "amount": {
            "type": "number",
            "example": 1539.89
          }
        }
      },
      "AcceptedDepositOrder": {
        "required": [
          "decimals",
          "fee",
          "targetAmount",
          "targetAsset",
          "to"
        ],
        "type": "object",
        "properties": {
          "targetAsset": {
            "type": "string",
            "example": "ETH"
          },
          "targetAmount": {
            "type": "number",
            "example": 1
          },
          "decimals": {
            "type": "number",
            "example": 18
          },
          "to": {
            "type": "string",
            "format": "hex string",
            "example": "0x"
          },
          "remark": {
            "type": "string",
            "example": ""
          },
          "fee": {
            "type": "number",
            "example": 0
          }
        }
      },
      "AcceptedWithdrawOrder": {
        "required": [
          "fee",
          "targetAmount",
          "targetAsset",
          "to"
        ],
        "type": "object",
        "properties": {
          "targetAsset": {
            "type": "string",
            "example": "ETH"
          },
          "targetAmount": {
            "type": "number",
            "example": 1
          },
          "to": {
            "type": "string",
            "format": "hex string",
            "example": "0x"
          },
          "remark": {
            "type": "string",
            "example": ""
          },
          "fee": {
            "type": "number",
            "example": 0
          }
        }
      },
      "AcceptedCFDOrder": {
        "required": [
          "amount",
          "closePrice",
          "createTimestamp",
          "fee",
          "guaranteedStop",
          "guaranteedStopFee",
          "leverage",
          "liquidationPrice",
          "liquidationTime",
          "margin",
          "openPrice",
          "state",
          "targetAsset",
          "ticker",
          "typeOfPosition",
          "uniAsset"
        ],
        "type": "object",
        "properties": {
          "ticker": {
            "type": "string",
            "example": "ETH"
          },
          "state": {
            "type": "array",
            "example": "OPENING",
            "items": {
              "type": "string",
              "enum": [
                "OPENING",
                "CLOSED",
                "FREEZED"
              ]
            }
          },
          "typeOfPosition": {
            "type": "array",
            "example": "BUY",
            "items": {
              "type": "string",
              "enum": [
                "BUY",
                "SELL"
              ]
            }
          },
          "targetAsset": {
            "type": "string",
            "example": "ETH"
          },
          "uniAsset": {
            "type": "string",
            "example": "USDT"
          },
          "openPrice": {
            "type": "number",
            "example": 1603.2
          },
          "amount": {
            "type": "number",
            "example": 1.5
          },
          "leverage": {
            "type": "number",
            "example": 5
          },
          "margin": {
            "$ref": "#/components/schemas/Margin"
          },
          "takeProfit": {
            "type": "number",
            "example": 100
          },
          "stopLoss": {
            "type": "number",
            "example": 100
          },
          "fee": {
            "type": "number",
            "example": 0.23
          },
          "guaranteedStop": {
            "type": "boolean",
            "example": true
          },
          "guaranteedStopFee": {
            "type": "number",
            "example": 0.71
          },
          "liquidationPrice": {
            "type": "number",
            "example": 1702
          },
          "liquidationTime": {
            "type": "number",
            "example": 1678870302
          },
          "createTimestamp": {
            "type": "integer",
            "example": 1678783902
          },
          "closePrice": {
            "type": "number",
            "example": 1501
          },
          "closeTimestamp": {
            "type": "number",
            "example": 1678870302
          },
          "closedType": {
            "type": "array",
            "example": "SCHEDULEÏ",
            "items": {
              "type": "string",
              "enum": [
                "SCHEDULE",
                "FORCED_LIQUIDATION",
                "STOP_LOSS",
                "TAKE_PROFIT",
                "BY_USER"
              ]
            }
          },
          "forcedClose": {
            "type": "boolean",
            "example": true
          },
          "remark": {
            "type": "string",
            "example": ""
          }
        }
      },
      "CandlestickData": {
        "required": [
          "x",
          "y"
        ],
        "type": "object",
        "properties": {
          "x": {
            "type": "string",
            "format": "date"
          },
          "y": {
            "type": "array",
            "example": [
              1620.74,
              1620.67,
              1544.09,
              1589.73
            ],
            "items": {
              "type": "number"
            }
          }
        }
      }
    }
  }
}
```
