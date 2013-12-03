# Description

This method is used for following a user.

# Method & URL

`POST` `https://www.coursepark.com/api/user/:userId/follower/:followerId`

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
		"userId": 10001,
		"followerId": 10002,
		"created": "2012-05-08T09:30:00Z",
	}
}
```