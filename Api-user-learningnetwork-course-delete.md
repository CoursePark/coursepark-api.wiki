# Description

This method is used for un-enrolling a user from a given course (or learning event).

# Method & URL

`DELETE` `https://secure.coursepark.com/api/user/:userId/learning-network/:learningNetworkId/course/:courseId`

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
	"data": true
}
```

# Error Codes