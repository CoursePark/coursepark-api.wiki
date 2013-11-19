# Description

This api is for a user leaving a public learning network.


# Method & URL

`DELETE` `https://www.coursepark.com/api/learning-network/:learningnetworkId/user/:userId`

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