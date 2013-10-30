# Description

This method is for creating a session under an event.

# Method & URL

`POST` `https://www.coursepark.com/api/course/event/:eventId/session`

# Authentication

ACCESS_USER_REQUIRED: Method requires a logged in user.

# Arguments

**title** (_Required_, `text`)
> The title for the Session.

**description** (_Optional_, `text`)
> The description for the Session.

**startDate** (_Required_, `datetime`, )
> The starting date and time for the session in the following format: `ISO-8601`, `Unix Timestamp (seconds)`, `YYYY-MM-DD HH:MM:SS T` or `YYYY-MM-DDThh:mm:ssTZD`.

**endDate** (_Required_, `datetime`)
> The end date and time for the session in the following format: `ISO-8601`, `Unix Timestamp (seconds)`,  `YYYY-MM-DD HH:MM:SS T` or`YYYY-MM-DDThh:mm:ssTZD`.

**instructorId** (_Optional_, `integer`)
> The instructor id for the Session.

**room** (_Optional_, `text`)
> The room for the session.

**notes** (_Optional_, `text`)
> Some additional notes for the session.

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
		"eventId": 1,
		"startDate": "2012-12-12T08:45:00Z",
		"endDate": "2012-12-12T09:45:00Z",
		"room": "new room",
                "notes": "notes 1",
		"duration": 3600,
                "instructorId": 1
	}
}
```

# Error Codes