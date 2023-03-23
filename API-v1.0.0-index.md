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
- [listTickers](https://github.com/CAFECA-IO/TideBit-DeFi/wiki/API-v1.0.0-market#listtickers)
- [listDepositCryptocurrencies](https://github.com/CAFECA-IO/TideBit-DeFi/wiki/API-v1.0.0-market#listDepositCryptocurrencies)
- [listWithdrawCryptocurrencies](https://github.com/CAFECA-IO/TideBit-DeFi/wiki/API-v1.0.0-market#listWithdrawCryptocurrencies)
- [getCandlestickData](https://github.com/CAFECA-IO/TideBit-DeFi/wiki/API-v1.0.0-market#getCandlestickData)
- [getCFDQuotation](https://github.com/CAFECA-IO/TideBit-DeFi/wiki/API-v1.0.0-market#getCFDQuotation) 
- [getTickerHistory](https://github.com/CAFECA-IO/TideBit-DeFi/wiki/API-v1.0.0-market#getTickerHistory) 
- [getGuaranteedStopFeePercentage](https://github.com/CAFECA-IO/TideBit-DeFi/wiki/API-v1.0.0-market#getGuaranteedStopFeePercentage) 
## UserContext
- [listHistories](https://github.com/CAFECA-IO/TideBit-DeFi/wiki/API-v1.0.0-user#listHistories)
- [addFavoriteTickers](https://github.com/CAFECA-IO/TideBit-DeFi/wiki/API-v1.0.0-user#addFavoriteTickers)
- [removeFavoriteTickers](https://github.com/CAFECA-IO/TideBit-DeFi/wiki/API-v1.0.0-user#removeFavoriteTickers)
- [listFavoriteTickers](https://github.com/CAFECA-IO/TideBit-DeFi/wiki/API-v1.0.0-user#listFavoriteTickers)
- [listBalances](https://github.com/CAFECA-IO/TideBit-DeFi/wiki/API-v1.0.0-user#listBalances)
- [sendEmailCode](https://github.com/CAFECA-IO/TideBit-DeFi/wiki/API-v1.0.0-user#sendEmailCode)
- [connectEmail](https://github.com/CAFECA-IO/TideBit-DeFi/wiki/API-v1.0.0-user#connectEmail)
- [connectTideBit](https://github.com/CAFECA-IO/TideBit-DeFi/wiki/API-v1.0.0-user#connectTideBit)
- [updateUserIcon](https://github.com/CAFECA-IO/TideBit-DeFi/wiki/API-v1.0.0-user#updateUserIcon)
- [listSubscribeStatus](https://github.com/CAFECA-IO/TideBit-DeFi/wiki/API-v1.0.0-user#listSubscribeStatus)
- [subscribeEmailNotifications](https://github.com/CAFECA-IO/TideBit-DeFi/wiki/API-v1.0.0-user#subscribeEmailNotifications)
- [subscribeNewsletters](https://github.com/CAFECA-IO/TideBit-DeFi/wiki/API-v1.0.0-user#subscribeNewsletters)
- [listReadNotifications](https://github.com/CAFECA-IO/TideBit-DeFi/wiki/API-v1.0.0-user#listReadNotifications)
- [readNotification](https://github.com/CAFECA-IO/TideBit-DeFi/wiki/API-v1.0.0-user#readNotification)
- [getPNL](https://github.com/CAFECA-IO/TideBit-DeFi/wiki/API-v1.0.0-user#getPNL)
- [listCFDTrades](https://github.com/CAFECA-IO/TideBit-DeFi/wiki/API-v1.0.0-trades#listCFDTrades)
- [getCFDTrade](https://github.com/CAFECA-IO/TideBit-DeFi/wiki/API-v1.0.0-trades#getCFDTrade)
- [createCFDTrade](https://github.com/CAFECA-IO/TideBit-DeFi/wiki/API-v1.0.0-trades#createCFDTrade)
- [updateCFDTrade](https://github.com/CAFECA-IO/TideBit-DeFi/wiki/API-v1.0.0-trades#updateCFDTrade)
- [closeCFDTrade](https://github.com/CAFECA-IO/TideBit-DeFi/wiki/API-v1.0.0-trades#closeCFDTrade)
- [listDepositTrades](https://github.com/CAFECA-IO/TideBit-DeFi/wiki/API-v1.0.0-trades#listDepositTrades)
- [createDepositTrade](https://github.com/CAFECA-IO/TideBit-DeFi/wiki/API-v1.0.0-trades#createDepositTrade)
- [listWithdrawTrades](https://github.com/CAFECA-IO/TideBit-DeFi/wiki/API-v1.0.0-trades#listWithdrawTrades)
- [createWithdrawTrade](https://github.com/CAFECA-IO/TideBit-DeFi/wiki/API-v1.0.0-trades#createWithdrawTrade)
## GeneralContext
- [reportIssue](https://github.com/CAFECA-IO/TideBit-DeFi/wiki/API-v1.0.0-general#reportIssue)
- [listNews](https://github.com/CAFECA-IO/TideBit-DeFi/wiki/API-v1.0.0-general#listNews)
- [getNews](https://github.com/CAFECA-IO/TideBit-DeFi/wiki/API-v1.0.0-general#getNews)
- [listCourses](https://github.com/CAFECA-IO/TideBit-DeFi/wiki/API-v1.0.0-general#listCourses)
- [getCourse](https://github.com/CAFECA-IO/TideBit-DeFi/wiki/API-v1.0.0-general#getCourse)
- [listNotifications](https://github.com/CAFECA-IO/TideBit-DeFi/wiki/API-v1.0.0-general#listNotifications)
- [getNotification](https://github.com/CAFECA-IO/TideBit-DeFi/wiki/API-v1.0.0-general#getNotification)
- [listFAQs](https://github.com/CAFECA-IO/TideBit-DeFi/wiki/API-v1.0.0-general#listFAQs)
- [getFAQ](https://github.com/CAFECA-IO/TideBit-DeFi/wiki/API-v1.0.0-general#getFAQ)
- [listJobs](https://github.com/CAFECA-IO/TideBit-DeFi/wiki/API-v1.0.0-general#listJobs) TideBit-DeFi 提供的工作機會
- [getJob](https://github.com/CAFECA-IO/TideBit-DeFi/wiki/API-v1.0.0-general#getJob) TideBit-DeFi 提供的工作細節
- [applyJob](https://github.com/CAFECA-IO/TideBit-DeFi/wiki/API-v1.0.0-general#applyJob) 應徵工作

# interfaces:
## ITickerData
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
## IApplyOrder
```typescript=
interface IApplyOrder {
  signature?: string;
}

```
## IApplyCFDOrder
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
## IApplyDepositOrder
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
## IApplyWithdrawOrder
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
## IAcceptedOrder
```typescript=
interface IAcceptedOrder {
  id: string;
  orderType: IOrderType;
  createTimestamp: number;
  orderStatus: IOrderStatusUnion;
}
```
## IAcceptedCFDOrder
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
## IAcceptedDepositOrder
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
## IAcceptedWithdrawOrder
```typescript=
interface IAcceptedWithdrawOrder extends IAcceptedOrder {
  targetAsset: string;
  targetAmount: number;
  to: string;
  remark?: string;
  fee: number;
}
```
## ICryptocurrency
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
## ICandlestickData
```typescript=
interface ICandlestickData {
  x: Date;
  open: number;
  high: number;
  low: number;
  close: number;
}
```
## IBalance
```typescript=
interface IBalance {
  currency: string;
  available: number;
  locked: number;
}
```
## INotification
```typescript=
interface INotification {
  id: string;
  timestamp: number;
  title: string;
  content: string;
  duration: [number, number];
  notificationLevel: INotificationLevel;
  isRead: boolean;
  public: boolean;
}
```
## ITickerHistoryData
```typescript=
interface ITickerHistoryData {
  date: Date;
  open: number;
}
```
## INews
```typescript=
interface INews {
  id: string;
  date: Date;
  title: string;
  subtitle: string;
  content: string;
}
```
## ICourse
```typescript=
interface ICourse {
  id: string;
  date: Date;
  title: string;
  subtitle: string;
  description: string;
  url: string;
}
```
## IIssue
```typescript=
interface IIssue {
  id: string;
  date: Date;
  title: string;
  email: string;
  subtitle: string;
  content: string;
}
```
## ISubscribeData
```typescript=
interface ISubscribeData {
  type: "EMAIL_NOTIFICATIONS" | "NEWS_LETTERS";
  subscribe: boolean;
}
```
## ITBEJob
```typescript=
interface ITBEJob {
  id: string,
  createDate: Date,
  jobTitle: string,
  location: string,
  salary: string,
  description: string,
}
```
## IFAQs
```typescript=
interface IFAQs {
  id: string;
  question: string;
  answer: string
}
```