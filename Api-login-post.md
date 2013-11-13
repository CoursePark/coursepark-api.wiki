# Description

This API is used for logging a user in.

# Method & URL

`POST` `https://www.coursepark.com/api/user/login`

# Authentication

ACCESS_PUBLIC: a public method.

# Arguments

**email** (_Required_, `text`)
> The user email.

**password** (_Required_, `text`)
> The user password.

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