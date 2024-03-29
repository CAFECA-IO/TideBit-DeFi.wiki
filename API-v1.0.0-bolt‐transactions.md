# listHistories
- description: list all CFD 

## Request

```
GET /api/v1/bolt-transactions/history
```

| name      |   type    | description | required | default |
| --------  | --------- | ----------- | -------- | ------- |
| orderType |   string  | bolt-transactions Type，orderType must be one of the following values: "CFD",  "DEPOSIT", "WITHDRAW", "SPOT"， return all types if not provided| false | undefined |
| begin     | timestamp | API will return bolt-transactions which was after this timestamp, timestamp present  by second is recommended, if timestamp is precent by millisecond, it will be transfer to second | false | 0 (1970/1/1 0:0:0) |
| end       | timestamp | API will return bolt-transactions which was before this timestamp, timestamp present  by second is recommended, if timestamp is precent by millisecond, it will be transfer to second | false | Infinity |
| limit     |  integer  | maximum length of bolt-transactions data array. maximum: Infinity, minimum: 0. | false | 10 |
| page      |  integer  | offset will be calculated by page and limit, page start with 1,bolt-transactions will present from `(page-1) * limit `| false|1| 