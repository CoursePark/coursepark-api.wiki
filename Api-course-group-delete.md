# Description

This method is for deleting a course (learning event) group.

# Method & URL

`DELETE` `https://secure.coursepark.com/api/course/group/:groupId`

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