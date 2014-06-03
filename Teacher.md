# Teacher

1. Get all teachers
2. Get teacher by id

## Get all teachers

```
GET /Teacher
```

**Parameters**

| Name | Type | Description |
|------|------|-------------|
| filter | ObjectID | specify filter ID to get teachers by filter |

**Example**

```json
{
 "filter" : "531306e2315ac99a19a79669"
}
```

**Response**

```json
[{
  "filter" : "531306e2315ac99a19a79669",
  "_id"    : "531306e7315ac99a19a7966a",
  "createdAt" : "2014-03-02T10:24:39.518Z",
  "name" : "John Smith",
  "__v" : 0
}]
```

## Get teacher by id

```
GET /Teacher/:_id
```

**Parameters**

| Name | Type | Description |
|------|------|-------------|
| _id   | ObjectID | teacher ID |

**Example**

```json
{
 "_id" : "531306e2315ac99a19a79669"
}
```

**Response**

```json
{
  "filter" : "531306e2315ac99a19a79669",
  "_id"    : "531306e7315ac99a19a7966a",
  "createdAt" : "2014-03-02T10:24:39.518Z",
  "name" : "John Smith",
  "__v" : 0
}
```