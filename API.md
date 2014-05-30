## API methods list

* /api/Group
* /api/Group/:id
* /api/Teacher
* /api/Teacher/:id
* /api/Room
* /api/Room/:id
* /api/Filter
* /api/Filter/:id
* /api/Schedule

## Parameters

*Example:* `/api/Schedule/Test?week=22`

This query returns schedule of Test from week 22


## Methods

### /api/Group
> **GET** get all groups

Parameters:
* *filter* - specify filter :id to get groups by filter

### /api/Group/:id
> **GET** get group by :id


----

### /api/Teacher
> **GET** get all teachers

Parameters:
* *filter* - specify filter :id to get groups by filter

### /api/Teacher/:id
> **GET** get teacher by ID


----

### /api/Room
> **GET** get all rooms

Parameters:
* *filter* - specify filter :id to get groups by filter

### /api/Room/:id
> **GET** get room by ID


----

### /api/Filter
> **GET** get all filters

### /api/Filter/:id
> **GET** get filter by ID


----

### /api/Schedule/:search
> **GET** get current week schedule by search string

Parameters:
* *week* - specify week number to get schedule of needed week