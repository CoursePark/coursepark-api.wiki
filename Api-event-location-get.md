# Description

This method is for accessing an event location or event location listings within a learning network.

# Method & URL

`GET` `https://www.coursepark.com/api/event/location/:locationId`

`GET` `https://www.coursepark.com/api/event/location/?learningNetworkId=1&query=new york`

# Authentication

**ACCESS_USER_REQUIRED:** Method requires a logged in user.

# Arguments

**locationId** (_Optional_, `integer`)
> An event location ID.

**learningNetworkId** (_Optional_, `integer`)
> A Learning Network ID.

**query** (_Optional_, `text`)
> Provide a search query that will be used to filter location `name`, `room`, `address`, `city`, `postal`, `province`, `country`, `creator`'s name, `learningNetwork`'s name.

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
		"deleted": false,
		"created": "2012-10-26T12:11:45Z",
		"modified": "2012-12-26T16:11:45Z",
		"creator": [
	            {
	                "id": 12,
	                "firstname": "creator first name",
	                "lastname": "creator last name"
	            }
                ],
		"learningNetwork": [
	            {
	                "id": 2,
	                "name": "Learning Network A"
	            }
                ],
		"country": [
	            {
	                "id": 39,
	                "code": "CA",
	                "name": "Canada"
	            }
                ],
		"stateProvince": [
	            {
	                "id": 5,
	                "code": "NL",
	                "name": "Newfoundland and Labrador"
	            }
                ]
	} 
}
```

# Error Codes