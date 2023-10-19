# listNews
- description: list news provide by TideBit-DeFi
## Request
### Request url
```typescript
GET /api/v1/news
```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| limit     | integer | maximum length of news. maximum: 50, minimum: 0. | false | 50 |
| asc       | boolean | if true, will return news order by time from old to new | false | false |


### Request Example

```typescript
GET /api/v1/news?limit=50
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
    "payload": [
        {
            "id": "new20230317_001",
            "date": "Fri Mar 17 2023 15:24:26 GMT+0800 (China Standard Time)",
            "title": "",
            "subtitle": "",
            "content": "",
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
    "message": "bad input parameterr",
    "payload": null
}
```
# getNews
- description: get news provide by TideBit-DeFi by id
## Request
### Request url
```typescript
GET /api/v1/news/[:id]
```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |


### Request Example

```typescript
GET /api/v1/news/new20230317_001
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
    "payload": {
        "id": "new20230317_001",
        "date": "Fri Mar 17 2023 15:24:26 GMT+0800 (China Standard Time)",
        "title": "",
        "subtitle": "",
        "content": "",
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
# listCourses
- description: list courses provide by TideBit-DeFi
## Request
### Request url
```typescript
GET /api/v1/courses
```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| limit     | integer | maximum length of news. maximum: 50, minimum: 0. | false | 50 |
| asc       | boolean | if true, will return news order by time from old to new | false | false |


### Request Example

```typescript
GET /api/v1/courses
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
    "payload": [
        {
            "id": "course20230317_001",
            "date": "Fri Mar 17 2023 15:24:26 GMT+0800 (China Standard Time)",
            "title": "",
            "subtitle": "",
            "description": "",
            "url": "",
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
    "message": "bad input parameterr",
    "payload": [
        {
            "id": "course20230317_001",
            "date": "Fri Mar 17 2023 15:24:26 GMT+0800 (China Standard Time)",
            "title": "",
            "subtitle": "",
            "description": "",
            "url": "",
        }
    ]
}
```
# getCourse
- description: get course by id
## Request
### Request url
```typescript
GET /api/v1/courses/[:id]
```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |


### Request Example

```typescript
GET /api/v1/courses/course20230317_001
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
    "payload": {
        "id": "course20230317_001",
        "date": "Fri Mar 17 2023 15:24:26 GMT+0800 (China Standard Time)",
        "title": "",
        "subtitle": "",
        "description": "",
        "url": "",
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
# listNotifications
- description: 
## Request
### Request url
```typescript
GET /api/v1/notifications
```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| limit     | integer | maximum length of notifications. maximum: 50, minimum: 0. | false | 50 |
| asc       | boolean | if true, will return notifications order by time from old to new | false | false |


### Request Example
```typescript
GET /api/v1/notifications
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
    "payload": [
        {
            "id": 'N20230317_001',
            "title": 'Happy Birthday to TideBit',
            "content": `Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor
  invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et
  accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata
  sanctus est Lorem`,
            "timestamp": 1679038219,
            "duration": [
                1672531200,
                1680220800,
            ],
            "notificationLevel": "INFO",
            "isRead": false,
            "public": true,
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
    "message": "bad input parameterr",
    "payload": null
}
```
# getNotification
- description: 
## Request
### Request url
```typescript
GET /api/v1/notifications/[:id]
```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |


### Request Example
```typescript
GET /api/v1/notifications/N20230317_001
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
    "payload": {
        "id": 'N20230317_001',
        "title": 'Happy Birthday to TideBit',
        "content": `Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor
  invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et
  accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata
  sanctus est Lorem`,
        "timestamp": 1679038219,
        "duration": [
            1672531200,
            1680220800,
        ],
        "notificationLevel": "INFO",
        "isRead": false,
        "public": true,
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
# listFAQs
- description: 
## Request
### Request url
```typescript
GET /api/v1/faqs
```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| limit     | integer | maximum length of faqs. maximum: 50, minimum: 0. | false | 50 |
| asc       | boolean | if true, will return faqs order by time from old to new | false | false |

### Request Example
```typescript
GET /api/v1/faqs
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
    "payload": [
        {
            "id": "FAQ20230317_001",
            "question": "",
            "answer": "",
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
# getFAQ
- description: 
## Request
### Request url
```typescript
GET /api/v1/faqs/[:id]
```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |


### Request Example

```typescript
GET /api/v1/faqs/FAQ20230317_001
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
    "payload": {
        "id": "FAQ20230317_001",
        "question": "",
        "answer": "",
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
# reportIssue
- description: 
## Request
### Request url
```typescript
POST /api/v1/issues
```
### body
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| issue  | IIssue | report content | true | ------- |

### Request Example
```typescript
POST /api/v1/issues

const issue = {
    date: "Fri Mar 17 2023 15:24:26 GMT+0800 (China Standard Time)",
    email: "emily.liang@mermer.cc",
    title: "",
    subtitle: "",
    content: "",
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
| payload  | IIssue \| null| response data |

### Response Example
- 成功的回傳
```json
{
    "powerby": "TideBit-DeFi api 1.0.0",
    "success": true,
    "code":  "00000000",
    "message": "result of report issue",
    "payload": {
        "id": "TBEIssue20230317_001",
        "date": "Fri Mar 17 2023 15:24:26 GMT+0800 (China Standard Time)",
        "email": "emily.liang@mermer.cc",
        "title": "",
        "subtitle": "",
        "content": "", 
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
# listJobs 
- description: TideBit-DeFi 提供的工作機會
## Request
### Request url
```typescript
GET /api/v1/jobs
```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| limit     | integer | maximum length of jobs. maximum: 50, minimum: 0. | false | 50 |
| asc       | boolean | if true, will return jobs order by time from old to new | false | false |


### Request Example

```typescript
GET /api/v1/jobs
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
    "payload": [
        {
            "id": "TBEJob20230317_001",
            "createDate": "Fri Mar 17 2023 15:24:26 GMT+0800 (China Standard Time)",
            "jobTitle": "",
            "location": "",
            "salary": "",
            "description": "",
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
    "message": "bad input parameterr",
    "payload": null
}
```
# getJob
- description: TideBit-DeFi 提供的工作細節
## Request
### Request url
```typescript
GET /api/v1/jobs/[:id]
```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |


### Request Example
```typescript
GET /api/v1/jobs/TBEJob20230317_001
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
    "payload": {
        "id": "TBEJob20230317_001",
        "createDate": "Fri Mar 17 2023 15:24:26 GMT+0800 (China Standard Time)",
        "jobTitle": "",
        "location": "",
        "salary": "",
        "description": "",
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
# applyJob 應徵工作
- description: 
## Request
### Request url
```typescript
POST /api/v1/jobs/[:id]
```
### Parameters
| name      | type    | description | required | default |
| --------  | ------- | ----------- | -------- | ------- |
| name  | string | name of applicant | true | ------- |
| applyDate  | Date | apply date | true | ------- |
| email  | string | email of applicant | true | ------- |
| cv  | string | cv | true | ------- |


### Request Example
```typescript
POST /api/v1/jobs/TBEJob20230317_001

const body = {
    name: "Emily Liang",
    applyDate: "Fri Mar 17 2023 15:24:26 GMT+0800 (China Standard Time)",
    email: "emily.liang@mermer.cc",
    cv: ""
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

