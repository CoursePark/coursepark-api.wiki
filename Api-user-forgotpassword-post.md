# Description

This API is for sending a forgot password email to the email given.

# Method & URL

`POST` `https://www.coursepark.com/api/user/forgot-password`

# Authentication

ACCESS_PUBLIC: a public method.

# Arguments

**email** (_Required_, `text`)
> The email address.

# Example Response

```json
{
	"status": {
		"code": 200,
		"message": "Ok",
		"type": "ok",
		"details": null
	},
	"data": {} 
}
```

# Error Codes