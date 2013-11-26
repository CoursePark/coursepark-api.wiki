# Description

This API is for adding an additional email to a user's account.

# Method & URL

`POST` `https://www.coursepark.com/api/user/:userId/email`

# Authentication

ACCESS_USER_REQUIRED: Method requires a logged in user.

# Arguments

**email** (_Required_, `string`)
> Email address to be added to the user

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
                "id": 2,
		"userId": 1,
                "email": "user@coursepark.com",
		"confirmed": false,
		"primary": false
        }
}
```

# Error Codes