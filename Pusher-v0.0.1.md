# Pusher Initialize
```typescrtip=
    const pusher = new Pusher(process.env.PUSHER_API_KEY, {
      cluster: process.env.PUSHER_CLUSTER,
      channelAuthorization: {
        transport: 'ajax',
        endpoint: `${process.env.PUSHER_ENDPOINT}/pusher/auth`,
        params: {
          deWT: getCookieByName('DeWT'),
        },
      },
    });
```
## Auth endpoint:
```env=
PUSHER_ENDPOINT=https://api.tidebit-defi.com/pusher/auth
```

# Channels
```typescript=
export type IPusherChannel = 'global-channel' | 'private-channel';
export interface IPusherChannelConstant {
  GLOBAL_CHANNEL: IPusherChannel;
  PRIVATE_CHANNEL: IPusherChannel;
}
export const PusherChannel: IPusherChannelConstant = {
  GLOBAL_CHANNEL: 'global-channel',
  PRIVATE_CHANNEL: 'private-channel',
};
```
## Public Channels
### subscribe 
* Channel Name: global-channel
```typescript=
const channelName = PusherChannel.GLOBAL_CHANNEL ｜ 'global-channel'
const channel = pusher.subscribe(channelName);
```
### Channel Events
* Events.TICKERS
* data 的資料格式: ITickerData

| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| currency  | string  | curreny symbol | true | - |
| chain  | string  | curreny name | true | - |
| price | number  | ticker price | true | - |
| priceChange | number  | 價格變化 | true | - |
| fluctuating | number  | 價格波動比例 | true | - |
| tradingVolume | number  | ticker 交易量 | true | - |
| upOrDown | string  | 當日漲跌 Trend = 'UP', 'DOWN', 'EQUAL' | true | - |
| lineGraphProps | string  | ticker 歷史價格{ dataArray: number[] } | true | - |

```typescript=
   channel.bind(Events.TICKERS, (data: ITickerData) => {
       // ...
   });
```
* Events.CANDLE_ON_UPDATE
* data 的資料格式: ICandlestick

| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| instId  | string  | same as ticker | true | - |
| candlesticks | ICandlestickData[]  | 數據 | true | - |

* ICandlestickData

| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| x  | Date  | 價格時間 | true | - |
| y  | ICandle  | 價格 | true | - |

* ICandlestickData

| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| x  | Date  | 價格時間 | true | - |
| y  | ICandle  | 價格 | true | - |

* ICandle

| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| open  | number | null  | open price | true | - |
| high  | number | null  | high price | true | - |
| low   | number | null  | low price | true | - |
| close  | number | null  | open price | true | - |

```typescript=
   channel.bind(Events.CANDLE_ON_UPDATE, (data: ICandlestick) => {
       // ...
   });
```
## Private Channels
* Channel Name: private-channel
```typescript=
const channelName = PusherChannel.PRIVATE_CHANNEL ｜ 'private-channel'
const channel = pusher.subscribe(channelName);
```
### Channel Events
* Events.BALANCE
* data 的資料格式: IBalance

| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| currency  | string  | curreny symbol | true | - |
| available | string  | available amount of currency | true | - |
| locked    | string  | locked amount of currency | true | - |

```typescript=
   channel.bind(Events.BALANCE, (data: IBalance) => {
       // ...
   });
```
* Events.CFD
* data 的資料格式: ICFDOrder

| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| id        | string  | unique key of order, provide by BOLT | true | - |
| ordertype | string  | TideBit-DeFi currently support 3 types of order: 'CFD', 'DEPOSIT', 'WITHDRAW' | false | CFD |
| orderStatus | string  | TideBit-DeFi support 4 types of orderStatus: 'WAITING', 'PROCESSING', 'SUCCESS', 'CANCELDED', 'FAILED' | true | - |
| txhash    | string  | unique transaction hash, provide by BOLT | true | - |
| fee       | number  | transaction fee, charge by BOLT | true | 0 |
| createTimestamp | number  | transaction create time | true | - |
| updatedTimestamp | number  | transaction update time | true | - |
| remark    | string  | note of transaction | false | - |
| ticker    | string  | ticker of transaction | true | - |
| state     | string  | TideBit-DeFi support 3 types of OrderState: 'OPENING', 'CLOSED', 'SUCCESS', 'FREEZED' | true | - |
| openPrice | number  | price of ticker | true | - |
| typeOfPosition | string  | TideBit-DeFi support 2 types of OrderState: 'BUY', 'SELL' | true | - |
| targetAsset | string  | 交易的目標幣種 | true | - |
| unitAsset | string  | 交易的計價幣種 | true | USDT |
| amount    | number  | 交易目標幣種的數量 | true | - |
| leverage    | number  | 交易槓桿（倍數） | true | 5  |
| margin    | IMargin  | 抵押品 {asset: 抵押幣種, amount: 抵押金額} | true | -  |
| guaranteedStop    | boolean  | 保證停損 | true | -  |
| liquidationPrice    | number  | 強制關倉價格 | true | -  |
| liquidationTime    | number  | 強制關倉時間 | true | -  |
| takeProfit    | number  | 獲利關倉價格 | false | -  |
| stopLoss    | number  | 停損關倉價格 | false | -  |
| guaranteedStopFee    | number  | 保證停損手續費 | true | -  |
| closePrice    | number  | 關倉價格 | false | -  |
| closeTimestamp    | number  | 關倉時間 | false | -  |
| closedType    | number  | 關倉類型  | false | -  |
| forcedClose    | number  | 交易槓桿（倍數） | SCHEDULE', 'FORCED_LIQUIDATION', 'STOP_LOSS', 'TAKE_PROFIT', 'BY_USER' | -  |
| pnl    | IPnL  | 獲利或損失，{type: ProfitState = 'PROFIT' | 'LOSS' | 'EQUAL', value: 金額} | false | -  |

```typescript=
   channel.bind(Events.CFD, (data: ICFDOrder) => {
       // ...
   });
```
* Events.BOLT_TRANSACTION
* data 的資料格式: IAcceptedOrder

| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| id        | string  | unique key of trasantion | true | - |
| ordertype | string  | TideBit-DeFi currently support 3 types of order: 'CFD', 'DEPOSIT', 'WITHDRAW' | false | - |
| createTimestamp | number  | transaction create time | true | - |
| sequence | number  | sequence on BOLT | true | - |
| txhash    | string  | unique transaction hash, provide by BOLT | true | - |
| applyData | IApplyOrder  | 交易申請內容 | true | - |
| receipt | IReceipt  | BOLT 提供的交易收據 | true | - |
| userSignature | string  | 用戶對交易申請單的簽名 | true | - |
| droneSignature | number  | 收交易的結點對交易收據的簽名 | true | - |
| locutusSignature | number  | 審核交易的結點對交易收據的簽名 | true | - |

* IReceipt

| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| sequence | number  | sequence on BOLT | true | - |
| txhash    | string  | unique transaction hash, provide by BOLT | true | - |
| balanceSnapshot    | string  | balance Snapshot provide by BOLT | true | - |
| orderSnapshot    | string  | order Snapshot provide by BOLT | true | - |

```typescript=
   channel.bind(Events.BOLT_TRANSACTION, (data: IAcceptedOrder) => {
       // ...
   });
```
# Ref:
[Pusher KM](https://github.com/CAFECA-IO/KnowledgeManagement/blob/master/TideBit-DeFi/pusher.md)