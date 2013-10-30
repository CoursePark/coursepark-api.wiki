# Description

This method is for updating a Learning Event.

# Method & URL

`PUT` `https://www.coursepark.com/api/course/event/:eventId`

# Authentication

ACCESS_USER_REQUIRED: Method requires a logged in user.

# Arguments

**name** (_Optional_, `text`)
> The name for the given event.

**description** (_Optional_, `text`)
> The description for the given event.

**numSeats** (_Optional_, `integer`)
> The number of seats available.

**price** (_Optional_, `decimal`)
> The price of the given event. If left `null`, the event is considered free.

**instructorId** (_Optional_, `integer`)
> The instructor id for the event.

**locationId** (_Optional_, `integer`)
> The location id for the event.

**contacts** (_Optional_, `text`)
> A list of event admin user IDs in a comma-separated or array format.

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
		"id": 1,
		"name": "New updated name",
		"description": "Updated group description",
		"numSeats": 5,
                "price": 19.95,
		"locationId": 1,
		"instructorId": 1,
		"contacts": [
	            {
	                "id": 1,
	                "firstname": "event admin first name 1",
	                "lastname": "event admin last name 1",
	            }
	            {
	                "id": 2,
	                "firstname": "event admin first name 2",
	                "lastname": "event admin last name 2",
	            }
                ]
	}
}
```

# Error Codes