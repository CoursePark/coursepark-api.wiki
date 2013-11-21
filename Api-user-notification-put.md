# Description

This api is for disabling or enabling a notification.

# Method & URL

`PUT` `https://www.coursepark.com/api/user/:userId/notification/:notificationId`

# Authentication

**ACCESS_LOGIN_REQUIRED:** Method requires a logged in user.

# Arguments

**learningNetworkId** (_Optional_, `integer`)
> The learning network Id.

**enabled** (_Required_, default=false, `boolean`)
> A flag to indicate to enable to disable a notification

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
		"userId": 2,
		"notificationId": 1,
		"learningNetworkId": 1
	}
}
```

# Error Codes