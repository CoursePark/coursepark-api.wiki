# Description

This method can be used for adding a course to a given Learning Network's descendants.

# Method & URL

`POST` `https://secure.coursepark.com/api/learning-network/:learningNetworkId/descendant/course/:courseId`

# Authentication

**ACCESS_LOGIN_REQUIRED:** Method requires a logged in user.

# Arguments

No required or optional arguments.

# Example Response

```json
{
	"status": {
		"code": 200,
		"message": "Ok",
		"type": "ok",
		"details": null
	},
	"data": [
		{
			"id": 1,
			"courseId": 1002,
			"learningNetworkId": 5,
			"numSeats": 0,
			"originLearningNetworkId": 80
		},
		{
			"id": 2,
			"courseId": 1002,
			"learningNetworkId": 6,
			"numSeats": 0,
			"originLearningNetworkId": 80
		}
	]
}
```

# Error Codes