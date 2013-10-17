# Description

This method is for updating a course (Learning Event) group.

# Method & URL

`PUT` `https://www.coursepark.com/api/course/group/:groupId`

# Authentication

**ACCESS_LOGIN_REQUIRED:** Access using User authentication or App authentication (App `is_Admin` flag is set to true).

# Arguments

**name** (_Optional_, `text`)
> The name for the given group.

**description** (_Optional_, `text`)
> The description for the given group.

**type** (_Optional_, `text`)
> The type of group this is. Options are `event`, `classroom_courses`, `webinars`, `conferences` and `other_courses`.

**numSeats** (_Optional_, `integer`)
> The number of seats available.

**price** (_Optional_, `decimal`)
> The price of the given group. If left `null`, the event is considered free.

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
		"id": 1,
		"courseId": 2,
		"name": "New updated name",
		"description": "Updated group description",
		"type": "webinars",
		"numSeats": 5,
                "price": 19.95,
		"locationId": 1,
		"instructorId": 1,
	}
}
```

# Error Codes