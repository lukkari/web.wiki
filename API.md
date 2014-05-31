## API methods list

* [/api/Group](#apigroup)
* [/api/Group/:id](#apigroupid)
* [/api/Teacher](#apiteacher)
* [/api/Teacher/:id](#apiteacherid)
* [/api/Room](#apiroom)
* [/api/Room/:id](#apiroomid)
* [/api/Filter](#apifilter)
* [/api/Filter/:id](#apifilterid)
* [[/api/Schedule/:search|API#apischedulesearch]]

## Parameters

*client_id*: id of your app  
*api_key*: api key that is generated using private key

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