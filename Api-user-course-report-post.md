# Description

This method is for creating course reports for a given user.

# Method & URL

`POST` `https://secure.coursepark.com/api/user/:userId/course/:courseId/report`

# Authentication

**ACCESS_LOGIN_REQUIRED:** Method requires a logged in user.

# Arguments

**attempt** (_Required_, default="1", `int`)
> The attempt number for the given report.

**status** (_Required_, default="Not Attempted", `text`)
> The current status for the user in the given course. Options are `Not Attempted`, `Aborted`, `Completed`, `Started` and `Not Passed`.

**score** (_Optional_, `text`)
> The score the user achieved in the course for this attempt.

**organization** (_Optional_, `text`)
> The organization for the report.

**description** (_Optional_, `text`)
> The description for the report.

**bookmarkUrl** (_Optional_, `text`)
> The bookmark URL for the report.

**courseType** (_Optional_, default="online", `text`)
> The type of course the report is for. Options are `online`, `quiz` and `external`.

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
		"cost": 19.99,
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