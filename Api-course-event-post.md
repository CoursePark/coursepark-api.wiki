# Description

This method is for creating an event for a learning event course.

# Method & URL

`POST` `https://www.coursepark.com/api/course/event`

# Authentication

ACCESS_USER_REQUIRED: Method requires a logged in user.

# Arguments

**courseId** (_Required_, `integer`)
> The learning event course id for the new event.

**name** (_Required_, `text`)
> The name for the new event.

**description** (_Required_, `text`)
> The text description for the new event.

**numSeats** (_Optional_, `integer`)
> The number of seats initially available for the event.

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
		"id": 2,
		"name": "new event name 2",
		"description": "new event description 2",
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