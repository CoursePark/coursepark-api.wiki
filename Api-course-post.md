# Description

This method is for creating a course (includes quizzes and learning events).

# Method & URL

`POST` `https://www.coursepark.com/api/course`

# Authentication

**ACCESS_LOGIN_REQUIRED:** Access using User authentication or App authentication (App `is_Admin` flag is set to true).

# Arguments

**sourceLearningNetworkId** (_Required_, `integer`)
> The source Learning Network ID.

**title** (_Required_, `text`)
> The title for the given course.

**description** (_Required_, `text`)
> The description for the given course.

**type** (_Required_, default="online", `text`)
> The type of course this is. Available options are `online`, `external`, 'quiz' and 'certification'.

**synopsis** (_Optional_, `text`)
> The synopsis for the given course.

**duration** (_Optional_, `text`)
> The duration for the given course.

**price** (_Optional_, `decimal`)
> The priceof the given course. If left `null`, the course is considered free.

**language** (_Required_, default="en", `text`)
> Available options are `en` and `fr`.

**source** (_Required_, default="user_upload", `text`)
> The source for where the course is coming from.

**published** (_Required_, default=false, `boolean`)
> If the course is published or not (`false` for draft mode, `true` for published).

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
		"id": 3,
		"sourceLearningNetworkId": 1,
		"title": "Sample Title",
		"description": "Sample Description",
		"type": "online",
		"synopsis": "Synopsis here",
		"duration": 5,
		"price": 19.99,
		"language": {
			"shortname": "fr",
			"name": "French"
		},
		"supportEmail": "me@example.com",
		"creationStatus": 1,
		"source": "campus"
	}
}
```

# Error Codes