# Description

This method is for accessing an event session or a list of sessions within an event.

# Method & URL

`GET` `https://www.coursepark.com/api/course/event/:eventId/session`

`GET` `https://www.coursepark.com/api/course/event/session/:sessionId`

# Authentication

**ACCESS_USER_REQUIRED:** Method requires a logged in user.

# Arguments

**eventId** (_Optional_, `integer`)
> An event ID.

**sessionId** (_Optional_, `integer`)
> A session ID.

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
		"title": "session title",
		"description": "session description",
		"startDate": "2012-05-08T08:45:00Z",
		"endDate": "2012-05-08T09:30:00Z",
		"room": "room 1",
                "instructor": [
	            {
	                "id": 1,
	                "firstname": "event admin first name 1",
	                "lastname": "event admin last name 1"
	            }
                ],
                "event": [
		    {
                        "id": 2,
		        "name": "event name",
		        "description": "event description",
                    }
                ]
  	}
}
```

# Error Codes