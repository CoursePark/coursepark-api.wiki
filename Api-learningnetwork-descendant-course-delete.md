# Description

This method is for deleting a given course from all of a given LN's descendants.

# Method & URL

`DELETE` `https://secure.coursepark.com/api/learningnetwork/:learningnetworkId/descendant/course/:courseId`

# Authentication

**ACCESS_USER_REQUIRED:** Method requires a logged in user.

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