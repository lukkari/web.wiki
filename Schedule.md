# Schedule

1. Get schedule by week

## Get schedule by week

```
GET /Schedule/:search?w=:week
```

**Parameters**

| Name | Type | Description |
|------|------|-------------|
| search | String | find this string's schedule |
| week | Number | week of needed schedule |

**Example**

```json
{
 "search" : "Kulmala Riikka",
 "week" : "23"
}
```

**Response**

```json
{
"title" : "Kulmala Riikka",
"weekdays" : [
  {
    "week" : 13,
    "weekday" : {
      "name" : "Monday",
      "num" : 1
    },
    "date" : {
      "day" : 24,
      "month" : 2
    },
    "subjects" : []
  },

  {
    "week" : 13,
    "weekday" : {
      "name" : "Tuesday",
      "num" : 2
    },
    "date" : {
      "day" : 25,
      "month":2
    },
    "subjects" : [
      {
        "_id" : "531309daa129d74320568659",
        "days" : [
          {
            "_id" : "531309daa129d7432056865a",
            "duration" : 4,
            "date" : "2014-03-06T10:15:00.000Z"
          }
        ],
        "teachers" : [
          {
            "_id" : "531306e7315ac99a19a796a3",
            "name" : "Kulmala Riikka"}
        ],
        "groups" : [
          {
            "_id" : "531306e7315ac99a19a7967d",
            "name" : "NKITIS11"
          }
        ],
        "rooms" : [
          {
            "_id" : "531306e7315ac99a19a796cc",
            "name" : "B3055 Kirjamo"}
        ],
        "name" : "Tietojohtaminen"
      }
    ]
  },
  ...
]
}
```