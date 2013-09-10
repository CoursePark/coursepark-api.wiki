# Description

This method is for updating a given course (includes quizzes and learning events).

# Method & URL

`PUT` `https://www.coursepark.com/api/course/:courseId`

# Authentication

**ACCESS_LOGIN_REQUIRED:** Access using User authentication or App authentication (App `is_Admin` flag is set to true).

# Arguments

**title** (_Optional_, `text`)
> The title for the given course.

**description** (_Optional_, `text`)
> The course description.

**synopsis** (_Optional_, `text`)
> The course synopsis.

**duration** (_Optional_, `integer`)
> The estimate duration to complete the given course.

**ceuTime** (_Optional_, `text`)
> The CEU time for the course.

**price** (_Optional_, `decimal`)
> The price for the course. Set to 0 for a free course.

**searchable** (_Optional_, `boolean`)
> Set to `true` if you want the given course to appear in the CourseMarket and CoursePark search. `false` otherwise.

**language** (_Optional_, `text`)
> Available options are `en` and `fr`.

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
		"sourceLearningNetworkId": 1,
		"title": "Updated Title",
		"description": "Updated Description",
		"type": "online",
		"synopsis": "Updated Synopsis",
		"duration": "3",
		"price": 19.99,
		"language": {
			"shortname": "en",
			"name": "English"
		},
		"supportEmail": "support@sameple.com",
		"creationStatus": 1,
		"source": "campus",
		"ceuTime": "ceuTime 3",
		"searchable": false
	}
}
```

# Error Codes