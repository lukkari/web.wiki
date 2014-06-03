# Group

1. Get all groups
2. Get group by id

## Get all groups

```
GET /Group
```

**Parameters**

| Name | Type | Description |
|------|------|-------------|
| filter | ObjectID | specify filter ID to get groups by filter |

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
  "name" : "AELTIS13 (aik.)",
  "__v" : 0
}]
```

## Get group by id

```
GET /Group/:_id
```

**Parameters**

| Name | Type | Description |
|------|------|-------------|
| _id   | ObjectID | group ID |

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
  "name" : "AELTIS13 (aik.)",
  "__v" : 0
}
```