# Description

This method is for creating a group for learning events.

# Method & URL

`POST` `https://www.coursepark.com/api/course/:courseId/group`

# Authentication

**ACCESS_LOGIN_REQUIRED:** Access using User authentication or App authentication (App `is_Admin` flag is set to true).

# Arguments

**name** (_Required_, `text`)
> The name for the new group.

**description** (_Required_, `text`)
> The text description for the new group.

**type** (_Required_, default="event",`text`)
> The type of group this is. Available options are `event`, `classroom_courses`, `webinars`, `conferences` and `other_courses`.

**numSeats** (_Optional_, `integer`)
> The number of seats initially available for the group.

**price** (_Optional_, `decimal`)
> The price of the given group. If left `null`, the group is considered free.

**instructorId** (_Optional_, `integer`)
> The instructor id for the group.

**locationId** (_Optional_, `integer`)
> The location id for the group.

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
		"name": "new group name 2",
		"description": "new group description 2",
		"type": "webinars",
		"numSeats": 5,
                "price": 19.95,
		"locationId": 1,
		"instructorId": 1,
	}
}
```

# Error Codes