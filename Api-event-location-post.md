# Description

This method is for creating an event location for learning network.

# Method & URL

`POST` `https://www.coursepark.com/api/event/location`

# Authentication

**ACCESS_USER_REQUIRED:** Method requires a logged in user.

# Arguments

**learningNetworkId** (_Required_, `integer`)
> The learningNetwork Id for the new location.

**name** (_Required_, `text`)
> The name for the new location.

**room** (_Optional_, `text`)
> The title of room for the new location.

**address1** (_Optional_, `text`)
> The address for the new location.

**address2** (_Optional_, `text`)
> The additional address for the new location.

**postal** (_Optional_, `text`)
> The postal code or zip code for the new location.

**city** (_Optional_, `text`)
> The city for the new location.

**countryCode** (_Optional_, `text`)
> The countryCode for the new location.

**stateProvinceCode** (_Optional_, `text`)
> The stateProvinceCode for the new location.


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
	                "lastname": "creator last name",
	            }
                ]
		"originLearningNetwork": [
	            {
	                "id": 2,
	                "name": "Learning Network A",
	            }
                ]
		"country": [
	            {
	                "id": 39,
	                "code": "CA",
	                "name": "Canada",
	            }
                ]
		"stateProvince": [
	            {
	                "id": 5,
	                "code": "NL",
	                "name": "Newfoundland and Labrador",
	            }
                ]
	} 
}
```

# Error Codes