# Description

This API is for activating an account giving an activation code.

# Method & URL

`POST` `https://www.coursepark.com/api/user/email/activate`

# Authentication

ACCESS_PUBLIC: a public method.

# Arguments

**activationCode** (_Required_, `text`)
> The activation code.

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