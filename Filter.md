# Filter

1. Get all filters
2. Get filter by id

## Get all filters

```
GET /Filter
```

**Parameters**

No parameters available

**Example**


**Response**

```json
[{
  "description" : "This is filter is used for testing",
  "_id"    : "531306e7315ac99a19a7966a",
  "createdAt" : "2014-03-02T10:24:39.518Z",
  "name" : "Test filter",
  "__v" : 0
}]
```

## Get filter by id

```
GET /filter/:_id
```

**Parameters**

| Name | Type | Description |
|------|------|-------------|
| _id   | ObjectID | filter ID |

**Example**

```json
{
 "_id" : "531306e2315ac99a19a79669"
}
```

**Response**

```json
{
  "description" : "This filter is used for testing",
  "_id"    : "531306e7315ac99a19a7966a",
  "createdAt" : "2014-03-02T10:24:39.518Z",
  "name" : "Test filter",
  "__v" : 0
}
```