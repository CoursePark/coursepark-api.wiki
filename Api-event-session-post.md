# Description

This method is for creating a session under an event.

# Method & URL

`POST` `https://www.coursepark.com/api/event/:eventId/session`

# Authentication

ACCESS_USER_REQUIRED: Method requires a logged in user.

# Arguments

**startDate** (_Required_, `datetime`, )
> The starting date and time for the session in the following format: `ISO-8601`, `Unix Timestamp (seconds)` or `YYYY-MM-DD HH:MM:SS T`.

**endDate** (_Required_, `datetime`)
> The end date and time for the session in the following format: `ISO-8601`, `Unix Timestamp (seconds)` or `YYYY-MM-DD HH:MM:SS T`.

**timezone** (_Optional_, `text`)
> The local timezone. For instance, 'America/St_Johns'.

**classroom** (_Optional_, `text`)
> The classroom number for the session.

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
		"eventId": 1,
		"startDate": "2012-12-12T08:45:00Z",
		"endDate": "2012-12-12T09:45:00Z",
		"timezone": "America/St_Johns",
		"classroom": "new room",
		"duration": 3600
	}
}
```

# Error Codes