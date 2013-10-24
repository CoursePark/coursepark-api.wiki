# Description

This method is for updating a course (Learning Event) group event.

# Method & URL

`PUT` `https://www.coursepark.com/api/course/group/event/:eventId`

# Authentication

**ACCESS_LOGIN_REQUIRED:** Access using User authentication or App authentication (App `is_Admin` flag is set to true).

# Arguments

**startDate** (_Optional_, `datetime`)
> The starting date and time for the given event. Should be in the following format: `ISO-8601`, `Unix Timestamp (seconds)` or `YYYY-MM-DD HH:MM:SS T`.

**endDate** (_Optional_, `datetime`)
> The end date and time for the given event. Should be in the following format: `ISO-8601`, `Unix Timestamp (seconds)` or `YYYY-MM-DD HH:MM:SS T`.

**facilitator** (_Optional_, `text`)
> The facilitator for the event.

**location** (_Optional_, `text`)
> The text location of the event.

**room** (_Optional_, `text`)
> The room number for the event.

**url** (_Optional_, `text`)
> A url for the event if one exists. Must be a valid url.

**notes** (_Optional_, `text`)
> Additional text notes for the event.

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
		"facilitator": "updated facilitator",
		"location": "updated location",
		"room": "updated room",
		"url": "http://www.google.com/updated",
		"notes": "updated notes",
		"institute": "updated institute",
                "instructorId": 1
	}
}
```

# Error Codes