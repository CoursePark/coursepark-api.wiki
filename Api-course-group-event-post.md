# Description

This method is for creating an event for learning events.

# Method & URL

`POST` `https://secure.coursepark.com/api/course/:courseId/group/:groupId`

# Authentication

**ACCESS_LOGIN_REQUIRED:** Method requires a logged in user.

# Arguments

**startDate** (_Optional_, `datetime`)
> The starting date and time for the event in the following format: `MM-DD-YYYY HH:MM:SS`.

**endDate** (_Optional_, `datetime`)
> The end date and time for the event in the following format: `MM-DD-YYYY HH:MM:SS`.

**facilitator** (_Optional_, `text`)
> The facilitator for the event.

**location** (_Optional_, `text`)
> The text location of the event.

**room** (_Optional_, `text`)
> The room number for the event.

**url** (_Optional_, `text`)
> The url for the event.

**notes** (_Optional_, `text`)
> Some additional notes for the event.

**institute** (_Optional_, `text`)
> The institute for the even.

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
		"groupId": 1,
		"startDate": "2012-12-12 08:45:00",
		"endDate": "2012-12-12 09:45:00",
		"facilitator": "updated facilitator",
		"location": "updated location",
		"room": "updated room",
		"url": "http://www.google.com/updated",
		"notes": "updated notes",
		"institute": "updated institute"
	}
}
```

# Error Codes