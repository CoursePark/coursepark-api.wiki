# Description

This method can be used for adding a course to a given Learning Network.

# Method & URL

`POST` `https://secure.coursepark.com/api/learning-network/:learningNetworkId/course/:courseId`

# Authentication

**ACCESS_LOGIN_REQUIRED:** Method requires a logged in user.

# Arguments

**originLearningNetwork** (_Optional_, `integer`)
> The origin learning network Id.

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
		"learningNetworkId": 2,
		"numSeats": 0,
		"originLearningNetworkId": 80
	}
}
```

# Error Codes