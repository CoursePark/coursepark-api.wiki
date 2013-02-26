# Description

This method is for deleting a learning network course.

# Method & URL

`DELETE` `https://secure.coursepark.com/api/learningnetwork/:learningnetworkId/course/:courseId`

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