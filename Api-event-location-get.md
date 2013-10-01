# Description

This method is for accessing course listings or an individual course. It is currently **under development** and is not available.

# Method & URL

`GET` `https://www.coursepark.com/api/event/location/:locationId`

`GET` `https://www.coursepark.com/api/event/location/?learningNetworkId=1`

# Authentication

**ACCESS_DENY:** Method requires a logged in user.

# Arguments

**id** (_Optional_, `integer`)
> An event location ID.

**learningNetworkId** (_Optional_, `integer`)
> A Learning Network ID.

# Example Response

```json
{
	"status": {
		"code": 200,
		"message": "Ok",
		"type": "ok",
		"details": null
	},
	"data": {
		"id": 2,
		"creatorId": 11,
		"name": "Whitter Hall",
		"room": "902",
		"address1": "1230 Amsterdam Ave",
		"address2": null,
		"postal": "10027",
		"city": "New York",
		"countryId": 230,
		"stateProvinceId": 50,
		"originTrainingAreaId": 1,		
	} 
}
```

# Error Codes