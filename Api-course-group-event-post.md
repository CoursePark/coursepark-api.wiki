# Description

This method is for creating an event for learning events.

# Method & URL

`POST` `https://www.coursepark.com/api/course/:courseId/group/:groupId`

# Authentication

**ACCESS_LOGIN_REQUIRED:** Access using User authentication or App authentication (App `is_Admin` flag is set to true).

# Arguments

**startDate** (_Required_, `datetime`, )
> The starting date and time for the event in the following format: `ISO-8601`, `Unix Timestamp (seconds)` or `YYYY-MM-DD HH:MM:SS T`.

**endDate** (_Required_, `datetime`)
> The end date and time for the event in the following format: `ISO-8601`, `Unix Timestamp (seconds)` or `YYYY-MM-DD HH:MM:SS T`.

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
> The institute for the event.

**timezone** (_Optional_, `text`)
> The local timezone. For instance, 'America/St_Johns'.

**title** (_Optional_, `text`)
> The title for the event.

**description** (_Optional_, `text`)
> The description for the event.

**instructorId** (_Optional_, `integer`)
> The instructor id for the event.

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
		"groupId": 1,
		"startDate": "2012-12-12T08:45:00Z",
		"endDate": "2012-12-12T09:45:00Z",
		"facilitator": "new facilitator",
		"location": "new location",
		"room": "new room",
		"url": "http://www.google.com",
		"notes": "new notes",
		"institute": "new institute",
		"instructorId": 1
	}
}
```

# Error Codes