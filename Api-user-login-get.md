# Description

This API is for getting the user's current session data if it exists.

# Method & URL

`GET` `https://www.coursepark.com/api/user/login`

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
	"data": {
		"id": 1,
		"email": "user@coursepark.com",
		"firstname": "user firstname",
		"lastname": "user lastname",
		"publicProfile": true,
	} 
}
```

# Error Codes