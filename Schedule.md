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
"week" : 13,
"weekdays" : [
  {
    "weekday" : {
      "name" : "Monday",
      "num" : 1
    },
    "date" : "2014-09-21T21:00:00.000Z",
    "subjects" : []
  },

  {
    "weekday" : {
      "name" : "Tuesday",
      "num" : 2
    },
    "date" :  "2014-09-21T21:00:00.000Z",
    "subjects" : [
      {
        "_id" : "531309daa129d74320568659",
        "date" : "2014-09-18T12:15:00.000Z",
        "duration" : 2,
        "subject" : {
          "_id" : "531309daa129d7432056865a",
          "name" : "Subject name"
        },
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
        ]
      }
    ]
  },
  ...
]
}
```