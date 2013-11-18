# Description

This API is used for removing a non-primary email from a user's account.

# Method & URL

`DELETE` `https://www.coursepark.com/api/user/:userId/email/:emailId`

# Authentication

ACCESS_USER_REQUIRED: Method requires a logged in user.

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
	"data": null
}
```

# Error Codes