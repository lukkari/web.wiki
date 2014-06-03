# Room

1. Get all rooms
2. Get room by id

## Get all rooms

```
GET /Room
```

**Parameters**

| Name | Type | Description |
|------|------|-------------|
| filter | ObjectID | specify filter ID to get rooms by filter |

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
  "capacity" : 0,
  "name" : "B2025",
  "__v" : 0
}]
```

## Get room by id

```
GET /Room/:_id
```

**Parameters**

| Name | Type | Description |
|------|------|-------------|
| _id   | ObjectID | room ID |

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
  "capacity" : 0,
  "name" : "B2025",
  "__v" : 0
}
```