# listNews
- description: 
## Request
### Request url
```typescript
GET /api/news
```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| limit     | integer | maximum length of news. maximum: 50, minimum: 0. | false | 50 |
| asc       | boolean | if true, will return news order by time from old to new | false | false |


### Request Example

```typescript
GET /api/news?limit=50
```
## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | INews[] \| null| response data |

### Response Example
- 成功的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": "list news",
    "payload": [],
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
# getNews
- description: 
## Request
### Request url
```typescript
GET /api/news/[:id]
```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |


### Request Example

```typescript
GET /api/news/new20230316_001
```
## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | INews \| null| response data |

### Response Example
- 成功的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": "Get news by id",
    "payload": {},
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
# listCourses
- description: 
## Request
### Request url
```typescript
GET /api/courses
```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| limit     | integer | maximum length of news. maximum: 50, minimum: 0. | false | 50 |
| asc       | boolean | if true, will return news order by time from old to new | false | false |


### Request Example

```typescript
GET /api/courses
```
## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | ICourse[] \| null| response data |

### Response Example
- 成功的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": "list courses",
    "payload": [],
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
# getCourse
- description: 
## Request
### Request url
```typescript
GET /api/courses/[:id]
```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |


### Request Example

```typescript
GET /api/courses/course20230316_001
```
## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | ICourse \| null| response data |

### Response Example
- 成功的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": "get course by id",
    "payload": {},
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
# listNotifications
- description: 
## Request
### Request url
```typescript
GET /api/notifications
```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| limit     | integer | maximum length of notifications. maximum: 50, minimum: 0. | false | 50 |
| asc       | boolean | if true, will return notifications order by time from old to new | false | false |


### Request Example
```typescript
GET /api/notifications
```
## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | INotification[] \| null| response data |

### Response Example
- 成功的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": "List Notifications",
    "payload": [],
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
# getNotification
- description: 
## Request
### Request url
```typescript
GET /api/notifications/[:id]
```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |


### Request Example
```typescript
GET /api/notifications/N20230316_001
```

## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | INotification \| null| response data |

### Response Example
- 成功的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": "get notification by id",
    "payload": {},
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
# listFAQs
- description: 
## Request
### Request url
```typescript
GET /api/faqs
```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| limit     | integer | maximum length of faqs. maximum: 50, minimum: 0. | false | 50 |
| asc       | boolean | if true, will return faqs order by time from old to new | false | false |

### Request Example
```typescript
GET /api/faqs
```
## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | IFAQs \| null| response data |

### Response Example
- 成功的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": "list FAQs",
    "payload": [],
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
# getFAQ
- description: 
## Request
### Request url
```typescript
GET /api/faqs/[:id]
```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |


### Request Example

```typescript
GET /api/faqs/FAQ20230317_001
```
## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | IFAQs \| null| response data |

### Response Example
- 成功的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": "get FAQs by id",
    "payload": {},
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
# reportIssue
- description: 
## Request
### Request url
```typescript
POST /api/issues
```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |


### Request Example
```typescript
POST /api/issues
```
## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | - \| null| response data |

### Response Example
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
# listJobs 
- description: TideBit-DeFi 提供的工作機會
## Request
### Request url
```typescript
GET /api/jobs
```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| limit     | integer | maximum length of jobs. maximum: 50, minimum: 0. | false | 50 |
| asc       | boolean | if true, will return jobs order by time from old to new | false | false |


### Request Example

```typescript
GET /api/jobs
```
## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | ITBEJob[] \| null| response data |

### Response Example
- 成功的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": "list Jobs",
    "payload": [],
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
# getJob
- description: TideBit-DeFi 提供的工作細節
## Request
### Request url
```typescript
GET /api/jobs/[:id]
```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |


### Request Example
```typescript
GET /api/jobs/TBEJob20230317_001
```
## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | ITBEJob \| null| response data |

### Response Example
- 成功的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": "Get Job Details by id",
    "payload": {},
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
# applyJob 應徵工作
- description: 
## Request
### Request url
```typescript
POST /api/jobs/[:id]
```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |


### Request Example
```typescript
POST /api/jobs/TBEJob20230317_001
```
## Response

### Response Parameters

| name     | type      | description |
| -------- | --------- | ----------- |
| powerby  | string    | TideBit-DeFi api 1.0.0 |
| success  | boolean   | request 成功或失敗 |
| code     | string    | response code |
| message  | string    | description of response data |
| payload  | boolean \| null| response data |

### Response Example
- 成功的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": "result of apply a job",
    "payload": true,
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

